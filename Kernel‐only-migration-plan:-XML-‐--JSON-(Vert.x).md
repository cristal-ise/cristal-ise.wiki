# Kernel-only migration plan: XML -> JSON (Vert.x)

1. Create a serialization abstraction in kernel
- Add `KernelSerializer` interface in `kernel` with `serialize(Object)` / `deserialize(String, Class<?>)` and generic `deserialize(String)`.
- Keep `CastorXMLUtility` behind a `CastorSerializerAdapter` for transition.
- Add new `VertxJsonSerializer` using `io.vertx.core.json.JsonObject`, `JsonArray`, and `Json.encode()/Json.decodeValue()`.
- Wire this through `Gateway.java` so call sites stop depending on `CastorXMLUtility` type directly.

2. Introduce JSON-first storage in kernel persistency
- Add `JsonClusterStorage` (parallel to `XMLClusterStorage.java`) with `.json` extension and Vert.x JSON parsing/writing.
- Implement backward compatibility: on read, try `.json` first, then `.xml` fallback.
- Keep write-path configurable (`kernel.storage.format=json|xml`) so rollout is controlled.

3. Replace marshalling entry points used across kernel
- Migrate `Gateway.getMarshaller().marshall/unmarshall` usages to serializer abstraction in:
  - `entity/proxy/*`
  - `lifecycle/instance/predefined/*`
  - `process/resource/*`
  - `utils/*Cache`
- Remove direct Castor assumptions from method names/vars (`xml`, `descXml`, etc.) where behavior becomes format-neutral.

4. Migrate `Outcome` model to JSON representation
- Add `JsonOutcome` in `persistency/outcome` with JSON payload (`JsonObject`) and path metadata.
- Port current XML utility behavior to JSON equivalents:
  - XPath-like accessors -> JSON pointer/path accessors
  - validation hooks -> JSON Schema-based validation entry point (or placeholder interface if schema migration is phase 2)
- Keep compatibility bridge so existing XML outcomes can still be read until data migration completes.

5. Data and bootstrap migration inside kernel only
- Convert kernel boot resources and map-driven payload dependencies that are currently XML-bound under `kernel/src/main/resources/boot` and `mapFiles`.
- For mapFiles/Castor mappings, deprecate in kernel and replace with JSON type registration (class -> codec rules) in code.

6. Testing and rollout
- Add/adjust tests in kernel:
  - storage roundtrip tests (`XMLClusterStorageTest` equivalent for JSON)
  - serialization parity tests for key domain objects
  - outcome manipulation/validation tests
- Add migration tests: mixed repository containing old `.xml` and new `.json` data.
- Rollout stages:
  - Stage A: dual read + XML write
  - Stage B: dual read + JSON write
  - Stage C: JSON-only (remove Castor dependencies from kernel)

7. Exit criteria
- No kernel runtime path requires Castor for normal operation.
- Kernel can bootstrap, read legacy XML clusters, and write JSON clusters.
- Kernel tests pass with storage format set to JSON.
- `kernel/pom.xml` no longer needs Castor runtime for active code paths (only optional compatibility profile, if kept).

## Implementation checklist (exact file-by-file order)

### Phase 1: Introduce serializer abstraction (no behavior change)

1. Create new interface  
File: `kernel/src/main/java/org/cristalise/kernel/utils/KernelSerializer.java`
- Define:
  - `String serialize(Object obj) throws InvalidDataException`
  - `Object deserialize(String data) throws InvalidDataException`
  - `<T> T deserialize(String data, Class<T> type) throws InvalidDataException`

2. Add Castor adapter  
File: `kernel/src/main/java/org/cristalise/kernel/utils/CastorSerializerAdapter.java`
- Wrap existing `CastorXMLUtility`.
- Implement `KernelSerializer`.
- Keep logic identical to current `marshall/unmarshall`.

3. Add Vert.x JSON serializer  
File: `kernel/src/main/java/org/cristalise/kernel/utils/VertxJsonSerializer.java`
- Implement `KernelSerializer` using:
  - `io.vertx.core.json.Json`
  - `io.vertx.core.json.JsonObject`
  - `io.vertx.core.json.JsonArray`
- Handle null marker consistently (replace `"<NULL/>"` convention with JSON `null` handling inside adapter).

4. Wire serializer into gateway (compat mode)  
File: `kernel/src/main/java/org/cristalise/kernel/process/Gateway.java`
- Add `static private KernelSerializer mSerializer`.
- Initialize `mSerializer = new CastorSerializerAdapter(new CastorXMLUtility(...))`.
- Add `getSerializer()` accessor.
- Keep `getMarshaller()` for backward compatibility in this phase.

5. Compile-only test update entrypoints  
Files:
- `kernel/src/test/java/org/cristalise/kernel/test/persistency/CastorXMLTest.java`
- `kernel/src/test/java/org/cristalise/kernel/test/persistency/DomainContextTest.java`
- `kernel/src/test/java/org/cristalise/kernel/test/process/MainTest.java`
- Add minimal tests for `KernelSerializer` contract in new file:
  - `kernel/src/test/java/org/cristalise/kernel/test/persistency/KernelSerializerContractTest.java`

### Phase 2: Introduce JSON storage path with dual-read

6. Add JSON cluster storage implementation  
File: `kernel/src/main/java/org/cristalise/storage/JsonClusterStorage.java`
- Copy structure of `XMLClusterStorage`.
- Default extension `.json`.
- For `OUTCOME`, return JSON outcome object (temporary wrapper acceptable in this phase).
- For non-outcome clusters, use `Gateway.getSerializer()`.
- Add read fallback: `.json` first, then `.xml`.

7. Extend storage type/config selection  
Files:
- `kernel/src/main/java/org/cristalise/kernel/persistency/ClusterStorageManager.java`
- `kernel/src/main/java/org/cristalise/kernel/SystemProperties.java` (if storage selector property lives here)
- Add config key: `kernel.storage.format` with values `xml|json`.
- Keep default `xml`.

8. Preserve XML storage behavior while enabling compatibility read  
File: `kernel/src/main/java/org/cristalise/storage/XMLClusterStorage.java`
- Optional: add fallback read for `.json` only if needed for rollback scenarios.
- Keep existing write logic unchanged in this phase.

9. Add storage tests  
Files:
- `kernel/src/test/java/org/cristalise/kernel/test/persistency/XMLClusterStorageTest.java` (augment with mixed data assertions)
- New: `kernel/src/test/java/org/cristalise/kernel/test/persistency/JsonClusterStorageTest.java`
- New test data dir:
  - `kernel/src/test/data/jsonstorage/...`

### Phase 3: Migrate runtime call sites to serializer abstraction

10. Replace direct marshaller access in caches/utilities  
Files:
- `kernel/src/main/java/org/cristalise/kernel/utils/ActDefCache.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/AgentDescCache.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/DescriptionObject.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/DescriptionObjectCache.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/DomainContextCache.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/ItemDescCache.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/PropertyDescriptionCache.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/RoleDescCache.java`
- `kernel/src/main/java/org/cristalise/kernel/utils/StateMachineCache.java`

11. Replace direct marshaller access in proxies/entities  
Files:
- `kernel/src/main/java/org/cristalise/kernel/entity/proxy/AgentProxy.java`
- `kernel/src/main/java/org/cristalise/kernel/entity/proxy/ItemProxy.java`
- `kernel/src/main/java/org/cristalise/kernel/entity/Job.java`
- `kernel/src/main/java/org/cristalise/kernel/entity/TraceableEntity.java`

12. Replace in predefined steps and resource import flow  
Files:
- `kernel/src/main/java/org/cristalise/kernel/lifecycle/instance/predefined/*.java` (all marshall/unmarshall users)
- `kernel/src/main/java/org/cristalise/kernel/lifecycle/instance/predefined/server/*.java` (same)
- `kernel/src/main/java/org/cristalise/kernel/process/resource/DefaultResourceImportHandler.java`
- `kernel/src/main/java/org/cristalise/kernel/process/module/ModuleManager.java`
- `kernel/src/main/java/org/cristalise/kernel/process/StandardClient.java`

13. Replace in transfer and property utilities  
Files:
- `kernel/src/main/java/org/cristalise/kernel/entity/transfer/TransferItem.java`
- `kernel/src/main/java/org/cristalise/kernel/entity/transfer/TransferSet.java`
- `kernel/src/main/java/org/cristalise/kernel/property/PropertyUtility.java`

### Phase 4: Outcome JSON migration

14. Introduce JSON outcome model  
File: `kernel/src/main/java/org/cristalise/kernel/persistency/outcome/JsonOutcome.java`
- Hold `JsonObject` payload + path-derived metadata.
- Add getters/setters parallel to required `Outcome` usage patterns.

15. Add outcome abstraction/boundary  
Files:
- `kernel/src/main/java/org/cristalise/kernel/persistency/outcome/Outcome.java`
- `kernel/src/main/java/org/cristalise/kernel/persistency/outcome/OutcomeInitiator.java`
- `kernel/src/main/java/org/cristalise/kernel/persistency/outcome/QueryOutcomeInitiator.java`
- Introduce format-neutral API boundary used by call sites.
- Keep XML outcome operational until full switch.

16. Validation layer migration scaffolding  
Files:
- `kernel/src/main/java/org/cristalise/kernel/persistency/outcome/OutcomeValidator.java`
- `kernel/src/main/java/org/cristalise/kernel/persistency/outcome/SchemaValidator.java`
- Add JSON-schema-compatible extension points.
- Do not remove XML schema validation yet.

17. Add/adjust outcome tests  
Files:
- Existing outcome tests under `kernel/src/test/java/org/cristalise/kernel/test/persistency/`
- Add: `JsonOutcomeTest.java`, `JsonOutcomeValidationTest.java`

### Phase 5: Bootstrap and mapping removal

18. Convert kernel boot resources to JSON  
Paths:
- `kernel/src/main/resources/boot/**` (`*.xml` -> `*.json` staged conversion)
- Keep mixed-mode loader in transition window.

19. Replace mapFiles dependency  
Paths:
- `kernel/src/main/resources/mapFiles/**`
- `kernel/src/main/java/org/cristalise/kernel/utils/CastorXMLUtility.java`
- Remove mapfile loading from normal startup path in `Gateway.java`.

20. Final dependency cleanup  
File: `kernel/pom.xml`
- Remove Castor runtime dependencies from default path.
- Keep optional compatibility profile if needed for legacy import tooling.

## Expected PR slices

PR 1: Serializer foundation (safe, no runtime behavior change)
- Files: `KernelSerializer`, `CastorSerializerAdapter`, `VertxJsonSerializer`, `Gateway` minimal wiring, contract tests.
- Merge gate: all existing kernel tests green.

PR 2: JSON storage implementation + config flag
- Files: `JsonClusterStorage`, `ClusterStorageManager`, `SystemProperties`, storage tests scaffolding.
- Merge gate: XML default unchanged, JSON mode basic put/get works.

PR 3: Cache/utilities migration to `Gateway.getSerializer()`
- Files: all cache and utility classes listed in step 10 + related tests.
- Merge gate: no direct `getMarshaller()` in migrated files.

PR 4: Proxy/entity migration to `Gateway.getSerializer()`
- Files: `AgentProxy`, `ItemProxy`, `Job`, `TraceableEntity` + tests.
- Merge gate: integration tests for job execution and proxy behavior pass.

PR 5: Predefined steps + resource/module import migration
- Files: predefined step classes, server predefined steps, `DefaultResourceImportHandler`, `ModuleManager`, `StandardClient`.
- Merge gate: bootstrap/import tests pass under XML mode.

PR 6: Outcome JSON model introduction (dual-mode)
- Files: `JsonOutcome`, outcome validators/initiators boundary changes + new tests.
- Merge gate: legacy XML outcome paths still pass; JSON outcome unit tests green.

PR 7: Boot resources/mapping transition
- Files: `boot/**`, loader updates, mapFiles deprecation path.
- Merge gate: kernel bootstrap succeeds in mixed mode.

PR 8: JSON write default + Castor demotion
- Files: storage config default, `Gateway` serializer default to Vert.x JSON, `pom.xml` cleanup/profile.
- Merge gate: full kernel test suite green in JSON mode; legacy XML read verified.

PR 9 (optional hardening): Castor removal from runtime
- Files: remove `getMarshaller()` usages and dead Castor branches.
- Merge gate: no runtime dependency on Castor classes in kernel default build.

## Done-definition checklist

- [ ] `Gateway` exposes serializer abstraction and all new code uses it.
- [ ] JSON cluster storage is available with `.json` write and `.xml` fallback read.
- [ ] No direct new usage of `CastorXMLUtility` outside compatibility adapter.
- [ ] Core runtime paths (proxy execution, predefined steps, resource import) work in JSON mode.
- [ ] Outcome operations have JSON-capable path with tests.
- [ ] Kernel bootstrap can run with JSON resources.
- [ ] Castor is optional or removed from default runtime path in `kernel/pom.xml`.
