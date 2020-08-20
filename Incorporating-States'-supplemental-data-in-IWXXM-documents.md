### Using State Extensions in IWXXM 
With the IWXXM Extensions published and accessible via the Internet, supplemental content can be included in the IWXXM documents the State produces and disseminates.

Continuing the example of providing supplemental data on the variablility of a cloud layer, the resulting IWXXM XML can appear like so,
```xml
<iwxxm:cloud>
    <iwxxm:AerodromeCloud>
        <iwxxm:layer>
            <iwxxm:CloudLayer>
                <iwxxm:amount xlink:href="http://codes.wmo.int/49-2/CloudAmountReportedAtAerodrome/BKN"/>
                <iwxxm:base uom="[ft_i]">900</iwxxm:base>
                <iwxxm:extension>
                    <CloudBaseVariability xmlns="http://www.weather.gov.xx/iwxxm-xx/1.0"
                        xsi:schemaLocation="http://www.weather.gov.xx/iwxxm-xx/1.0 URL-path/to/StateExtensionSchema.xsd">
                        <low uom="[ft_i]">900</low>
                        <high uom="[ft_i">1100</high>
                    </CloudBaseVariability>
                </iwxxm:extension>
            </iwxxm:CloudLayer>
        </iwxxm:layer>
    </iwxxm:AerodromeCloud>
</iwxxm:cloud>
```
The first element in the \<iwxxm:CloudLayer\> **\<extension\>** code block is the CloudBaseVariability element defined in the State's schema file. This element contains additional attributes, *xmlns* and *xsi:schemaLocation*.  The first attribute indicates a change to a default namespace -- the one belonging to the State.  The second attribute indicates where XML content belonging to the State's namespace can be found on the Internet, in other words, where the State's schema file is located. In this XML snippet, the scope of the State's namespace is limited to elements located within \<CloudBaseVariability\>.

Annex 3 to the Convention on International Civil Aviation allows for supplementary information to appear in the meteorological products described therein. The IWXXM data model accounts for these situations by providing **\<extension\>** elements in many of the schemas' complex XML types which the States can use.