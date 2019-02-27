External links to use groovy language for a DSL:

- http://www.groovy-lang.org/style-guide.html
- http://www.groovy-lang.org/dsls.html

# Schema
An Item requires a valid schema (see XMLSchema for more details). Creating an XSD with few elements is relatively easy but as it grows readability is becoming a problem. The CRISTAL-iSE DSL based on Groovy scripting is used to address this challenge.

**Exapmle:**
```groovy
Schema('test', 'Employee', 0) {
    struct(name: 'Employee', documentation: 'Employee data', useSequence: true) {
        field(name: 'Name', type: 'string') {
            dynamicForms(label: 'UserName')
        }
        field(name: 'Title', type: 'string', values: ['Mr','Mrs','Miss','Ms','Sir','Dr','dr'])
        field(name: 'Department', type: 'string') {
            listOfValues(scriptRef: 'Department_QueryList:0')
        }
        field(name: 'DateOfHire', type: 'date', multiplicity: '0..1')
    }
}
```

**Schema** - defines the nameSpace, name and version and structure of the XML Schema to be generated.


* struct - defines a element which contains other elements. It is a Groovy closure used to build the elements of the schema definition.
  * struct - defines a element which contains other elements
  * multiplicity - provides values for minOccurs and maxOccurs
  * attribute - defines an attribute of the element (struct or field)
    * values - provides values for the enumeration
    * type - the schema element type. It could be one of the following: string, decimal, integer, boolean. date, time
    * pattern - regex pattern to evaluate the vaule of the attribute
  * field - defines element.within the struct
    * multiplicity - provides values for minOccurs and maxOccurs
    * values - provides values for the enumeration
    * pattern - regex pattern to evaluate the vaule of the feild
    * type - the schema element type. It could be one of the following: string, decimal, integer, boolean, date, time 
    * unit - defines an attribute called unit within the element defined by field
    * values - provides values for the enumeration of the unit
    * listOfValues - a field argument used to get list of items from a script
    * dynamicForms - provides dynamic field capabilities for WebUI.  A field based on metadata.

|Property|Type|Description|
| ------- | - | --------- |
|hidden|Boolean|Makes the field visible or not|
|required|Boolean|Makes the field mandatory if true|
|disabled|Boolean|Field is disabled|
|multiple|Boolean|Allows multiple values or entries|
|label|String|The custom label to be used for the field|
|type|String|A textfield, textarea, radio button etc|
|inputType|String|Examples are text and password|
|min|Integer|The minimum value|
|max|Integer|The maximum value|
|value|String|Default value|
|updateScriptRef|String|Defines the Script name and version which is executed when the from generated from the XML Schema has to be updated|
|updateQueryRef|String|Defines the Query name and version which is executed when the from generated from the XML Schema has to be updated|
