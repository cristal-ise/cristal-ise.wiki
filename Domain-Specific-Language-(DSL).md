Read this documents to learn how groovy language can be used to build internal DSL:

- https://martinfowler.com/books/dsl.html
- http://www.groovy-lang.org/style-guide.html
- http://www.groovy-lang.org/dsls.html

# Purpose
DSL was created to ease the management of cristal-ise resources, especially the generation and maintenance of XML files. Currently it can generate and update all files required to build and bootstrap a module, but ultimately it can replace the complete boostrap mechanism. Also it can be used to generate XMLs and resource Items for unit and functional tests.

## Define a Schema
Creating an XSD with few fields (elements) is relatively easy but as number or the complexity of elements grows the readability of the XSD becoming a problem. The CRISTAL-iSE DSL based on Groovy scripting is used to address this challenge.

**Comprehensive Example:**
```groovy
Schema('test', 'Employee', 0) {
  struct(name: 'Employee', documentation: 'Employee data', useSequence: true) {
    dynamicForms(width: '50%')
    field(name: 'Name', type: 'string') {
      dynamicForms(label: 'UserName') {
        warning (pattern: '^[A-Za-z]{1,12}$', message: 'Can only contain letters, maximum 12')
      }
    }
    field(name: 'Title', type: 'string', values: ['Mr','Mrs','Dr'])
    field(name: 'Department', type: 'string') {
      listOfValues(scriptRef: 'Department_QueryList:0')
    }
    field(name: 'DateOfHire', type: 'date', multiplicity: '0..1') {
      dynamicForms {
        warning (expression: "var m = moment(element.value, 'YYYY-MM-DD'); m.isValid();", message: 'Has to be in YYYY-MM-DD format')
      }
    }
  }
}
```

### Schema
Defines the XML Schema which is stored in description `Schema Item` (the equivalent of an xsd file)
* Parameters
  * namespace(optional) - normally the namespace of the module which is added to the DomainPath
  * name - name of the Schema Item
  * version - version of the Schema Item
  * closure - includes the following elements to define the actual structure
    * [struct](#struct)

### struct
Defines an xml element which contains other elements (i.e. xs:complexType)
* Parameters
  * `name` - name of the element, it is often the root element
  * `documentation` - defines xs:documentation within the xs:annotation
  * `useSequence` - whether the xs:complexType is a xs:sequence or xs:all (default)
  * `multiplicity` - specifies the minOccurs and maxOccurs xsd elements
  * `closure` - includes the following elements to define the actual content of the element
    * [struct](#struct)
    * [dynamicForms](#struct-dynamicForms)
    * [attribute](#struct-attribute)
    * [field](#field) 

### *struct* dynamicforms
Provides customization capabilities for WebUI.  
* Parameters:
  * `width` - specifies the width of the form. The width can be in % or in px or whatever HTML allows. See example above.

### *struct* attribute
Defines an xs:attribute of the xml element. it can be used for building struct and field
* Parameters
  * `multiplicity` - can only be 1, 0..1 or 1..1. calculates the `required` flag of attribute
  * `values` - provides accepted values for the xs:enumeration
  * `type` - the schema element type. It could be one of the following: string, decimal, integer, boolean. date, time
  * `pattern` - regex pattern to evaluate the value
  * `default` - default value
  * `range` - example: `[0..10)` - defines values for xs:minExclusive, xs:minInclusive, xs:maxExclusive, xs:maxInclusive
  * `totalDigits` - Specifies the exact number of digits allowed. Must be greater than zero
  * `fractionDigits` - Specifies the maximum number of decimal places allowed. Must be equal to or greater than zero

### **field**
Defines element within the struct. Inherits all functionalities of [attribute](#attribute)
* Parameters
  * `multiplicity` - extends attribute to provides values for minOccurs and maxOccurs and to accept xs:maxOccurs greater than 1 or unbounded
  * closure - includes the following elements to define extra functionality
    * [unit](#field-unit)
    * [listOfValues](#field-listOfValues)
    * [dynamicForms](#field-dynamicForms)
    * [warning](#field-warning)

### *field* unit
Defines an xs:attribute called `unit` within the element defined by field
* Paremeters
  * `values` - provides values for the xs:enumeration of the unit
  * `default` - default value of the xs:attribute

### *field* listOfValues
a field argument used to get list of items from a script

| Property | Type | Description |
| -------- | ---- | ----------- |
| scriptRef | String | Defines the Script name and version (e.g. GetShiftNames:0') |
| queryRef | String | Defines the Query name and version (e.g. QueryShiftNames:0') |
| propertyNames| String | Comma separated list of ItemProperty names |
| inputName| String | The name of the input variable |
| values | List<String> | Use these values as html option |

### *field* dynamicForms
Provides customization capabilities for WebUI

| Property | Type | Description |
| -------- | ---- | ----------- |
| hidden | Boolean | Makes the field visible or not |
| required | Boolean | Makes the field mandatory if true |
| disabled | Boolean | Field is disabled |
| multiple | Boolean | Allows multiple values or entries |
| label | String | The custom label to be used for the field |
| type | String | A textfield, textarea, radio button etc |
| inputType | String | Examples are text and password|
| min | Integer | The minimum value |
| max | Integer | The maximum value |
| mask | String | String compatible with the Mask input component of primeng |
| value | String | Default value |
| updateScriptRef | String | Defines the Script name and version which is executed when the from generated from the XML Schema has to be updated |
| updateQueryRef | String |Defines the Query name and version which is executed when the from generated from the XML Schema has to be updated |
| warning| Warning | Defines Acceptable warnings or limits in the field via regex pattern or javascript expression |

<p style="margin-left: 20px">

### *field* warning
Displays a warning on the field, but the value can be saved, the field is still valid.  
The warning is shown if the field does not match the **pattern **or if the **expression** evaluates to false.

| Property | Type | Description |
| -------- | ---- | ----------- |
| pattern | String | Regex pattern to be tested in webui (e.g. `'^[0-9]{1,4}$'`) |
| expression | String | Javascript condition to be evaluated in webui (e.g. `'element.value < 5000'`). The values of other fields can be referenced in the following way: (e.g. `'element.value <= form.group.find(element => element.id === "AllocatedQuantity").value'`) form is initiated in webui-lib |
| message | String | Warning message if the pattern doesn't match or expression evaluates to false |
</p>