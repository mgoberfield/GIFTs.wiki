Although the IWXXM **\<extension\>** elements allows for arbitrary XML content to appear within them, in order for the IWXXM document to be considered valid, all XML content within it must refer to a schema. Consumers of IWXXM documents require a copy of all schemas used to construct the document in order to perform validation. Therefore if a State disseminates IWXXM documents containing extension elements, the schema on which the extension content is based must be made available. This can be easily accomplished by posting the schema files on a web page in a similar manner as the [WMO](https://schemas.wmo.int/iwxxm/3.0) or the [United States](https://nws.weather.gov/schemas/iwxxm-us/3.0) for IWXXM consumers to download.

This wiki page is not a comprehensive "How to create an XML schema" guide--there are plenty of tutorials on the internet and books for that. This is a very concise introduction of how a State can get started in creating one.

It is important that a unique [namespace](https://en.wikipedia.org/wiki/XML_namespace) for the State extension types is declared.  The character string is assigned to the **targetNamespace** attribute in the **\<schema\>** element. This effectively 'tags' all of the XML types that the State defines within the schema file. There is no formal guidance or regulation regarding the targetNamespace string, only that it be unique.
## A simple example
To illustrate a State extension schema, let's write one containing an XML type that encodes the variability of a cloud base height.

Start with an empty schema:
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified">
</xs:schema>
```
The 'elementFormDefault' attribute set to 'qualified' means that any component defined within the schema will 'belong' to the targetNamespace.  Let's create a character string for the targetNamespace.  As standard practice and convention, it looks like a URI to reduce the probablity of duplication, e.g., 'http://weather.gov.xx/iwxxm-xx/1.0'. The 'xx' portion of the string can be the 2-letter code of the State.  
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" targetNamespace='http://www.weather.gov.xx/iwxxm-xx/1.0'>
</xs:schema>
```
To properly encode the variability of a cloud base, an XML complex type, called 'CloudBaseVariabilityType', will contain two components: the highest and lowest values observed.  To describe these values fully, one should provide the unit of measure associated with these values.  To faciliate this, one can make use of, and is strongly encouraged to do so, existing types that can: 1) express a value; 2) provide a unit-of-measure attribute.  The GML XML package has just the type: [LengthType](http://www.datypic.com/sc/niem21/t-gml32_LengthType.html). To use GML components, it needs to be *imported* into the schema:
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" targetNamespace='http://www.weather.gov.xx/iwxxm-xx/1.0'>
  <xs:import namespace='http://www.opengis.net/gml/3.2' schemaLocation='http://schemas.opengis.net/gml/3.2.1/gml.xsd'/>
</xs:schema>
```
To be clear as to which components belong to which namespace, define some namespace *prefixes* to indicate this. Putting these prefixes in the **\<xs:schema\>** element provides file-wide scope.
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" targetNamespace='http://www.weather.gov.xx/iwxxm-xx/1.0'
 xmlns:ns1='http://www.weather.gov.xx/iwxxm-xx/1.0' xmlns:gml='http://www.opengis.net/gml/3.2'>
  <xs:import namespace='http://www.opengis.net/gml/3.2' schemaLocation='http://schemas.opengis.net/gml/3.2.1/gml.xsd'/>
</xs:schema>
```
Now we can use GML components in creating the desired complex type:
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" targetNamespace="http://www.weather.gov.xx/iwxxm-xx/1.0"
    xmlns:ns1="http://www.weather.gov.xx/iwxxm-xx/1.0" xmlns:gml="http://www.opengis.net/gml/3.2">
    <xs:import namespace="http://www.opengis.net/gml/3.2" schemaLocation="http://schemas.opengis.net/gml/3.2.1/gml.xsd"/>
    <xs:complexType name="CloudBaseVariabilityType">
        <xs:sequence>
            <xs:element name="low" type="gml:LengthType"/>
            <xs:element name="high" type="gml:LengthType"/>
        </xs:sequence>
    </xs:complexType>
</xs:schema>
```
Now that a new XML complex type has been created, a variable of that type needs to be defined, cloudBaseVariability, so that it can be used within the IWXXM **\<extension\>** element.  
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" targetNamespace="http://www.weather.gov.xx/iwxxm-xx/1.0"
    xmlns:ns1="http://www.weather.gov.xx/iwxxm-xx/1.0" xmlns:gml="http://www.opengis.net/gml/3.2">
    <xs:import namespace="http://www.opengis.net/gml/3.2" schemaLocation="http://schemas.opengis.net/gml/3.2.1/gml.xsd"/>
    <xs:complexType name="CloudBaseVariabilityType">
        <xs:sequence>
            <xs:element name="low" type="gml:LengthType"/>
            <xs:element name="high" type="gml:LengthType"/>
        </xs:sequence>
    </xs:complexType>
    <xs:element name="CloudBaseVariability" type="ns1:CloudBaseVariabilityType"/>
</xs:schema>
```
Finally, although optional, it is helpful to consumers of the State's IWXXM documents to provide documentation on the components of the extension schema.  Presumably much of the text could come from the State's governance documentation for the Annex 3 product.
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" targetNamespace="http://www.weather.gov.xx/iwxxm-xx/1.0"
    xmlns:ns1="http://www.weather.gov.xx/iwxxm-xx/1.0" xmlns:gml="http://www.opengis.net/gml/3.2">
    <xs:import namespace="http://www.opengis.net/gml/3.2" schemaLocation="http://schemas.opengis.net/gml/3.2.1/gml.xsd"/>
    <xs:complexType name="CloudBaseVariabilityType">
        <xs:sequence>
            <xs:element name="low" type="gml:LengthType">
                <xs:annotation>
                    <xs:documentation>Minimum cloud base height observed during sampling period</xs:documentation>
                </xs:annotation>
            </xs:element>
            <xs:element name="high" type="gml:LengthType">
                <xs:annotation>
                    <xs:documentation>Maximum cloud base height observed during sampling period</xs:documentation>
                </xs:annotation>
            </xs:element>
        </xs:sequence>
    </xs:complexType>
    <xs:element name="CloudBaseVariability" type="ns1:CloudBaseVariabilityType">
        <xs:annotation>
            <xs:documentation>Variable cloud base height shall be reported if base varies significantly during the sampling period of the report.
Considered significant if cloud base is less than 1000 [ft_i] and varies more than 200 ft;
  base between 1000 and 2000 [ft_i] and varies more than 400 ft;
  base between 2000 and 3000 [ft_i] and varies more than 500 ft.</xs:documentation>
        </xs:annotation>
    </xs:element>
</xs:schema>
```
With this schema now completed and posted on the Internet, the State can disseminate their IWXXM documents containing supplementary content.