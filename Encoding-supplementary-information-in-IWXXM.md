## Introduction
Annex 3 to the Convention on International Civil Aviation allows for supplementary information to appear in the meteorological products described therein.  In addition, a number of States have filed differences with the ICAO indicating one or more deviations from the standards and recommended practices described for these products. The IWXXM data model accounts for these situations by providing **\<extension\>** elements in many of the schemas' complex XML types.  These elements allow States to include non-Annex 3 and supplemental content in their IWXXM documents.  This wiki describes how to use them and shows an example of their use.

### The IWXXM \<extension\> elements
As mentioned previously, the **\<extension\>** elements are optional and appear in many of complex XML types defined in the schemas.  The following table indicates which IWXXM complex types contain the element.
|Schema|XML Complex Type  |
|--|--|
|common|AerodromeCloudForecastType|
|common|AerodromeSurfaceWindTrendForecastType|
|common|CloudLayerType|
|airmet|AIRMETEvolvingConditionCollectionType|
|airmet|AIRMETEvolvingConditionType|
|airmet|AIRMETType|
|metarSpeci|AerodromeCloudType|
|metarSpeci|AerodromeHorizontalVisibilityType|
|metarSpeci|AerodromeRunwayStateType|
|metarSpeci|AerodromeRunwayVisualRangeType|
|metarSpeci|AerodromeSeaConditionType|
|metarSpeci|AerodromeSurfaceWindType|
|metarSpeci|AerodromeWindShearType|
|metarSpeci|METARType|
|metarSpeci|MeteorologicalAerodromeObservationType|
|metarSpeci|MeteorologicalAerodromeTrendForecastType|
|metarSpeci|SPECIType|
|sigmet|SIGMETEvolvingConditionCollectionType|
|sigmet|SIGMETEvolvingConditionType|
|sigmet|SIGMETPositionCollectionType|
|sigmet|SIGMETPositionType|
|sigmet|SIGMETType|
|sigmet|TropicalCycloneSIGMETEvolvingConditionCollectionType|
|sigmet|TropicalCycloneSIGMETPositionCollectionType|
|spaceWxAdvisory|SpaceWeatherAdvisoryType|
|spaceWxAdvisory|SpaceWeatherAnalysisType|
|spaceWxAdvisory|SpaceWeatherRegionType|
|taf|AerodromeAirTemperatureForecastTAFType|
|taf|MeteorologicalAerodromeForecastType|
|taf|TAFType|
|tropicalCycloneAdvisory|TropicalCycloneAdvisoryType|
|tropicalCycloneAdvisory|TropicalCycloneForecastConditionsType|
|tropicalCycloneAdvisory|TropicalCycloneObservedConditionsType|
|volcanicAshAdvisory|VolcanicAshAdvisoryType|
|volcanicAshAdvisory|VolcanicAshCloudForecastType|
|volcanicAshAdvisory|VolcanicAshCloudObservedOrEstimatedType|
|volcanicAshAdvisory|VolcanicAshForecastConditionsType|
|volcanicAshAdvisory|VolcanicAshObservedOrEstimatedConditionsType|
|volcanicAshAdvisory|WindObservedOrEstimatedType|

The optional **\<extension\>** elements appear at the end of each IWXXM type listed.  To illustrate,
```xml
<METAR>
    <issueTime></issueTime>
    <aerodrome></aerodrome>
    <observationTime></observationTime>
    <observation></observation>
    <trendForecast></trendForecast>
    <extension></extension>
</METAR>
```

```xml
<CloudLayer>
    <amount/>
    <base/>
    <cloudType/>
    <extension></extension>
</CloudLayer>
```
And all of these complex types can have an unlimited number of **\<extension\>** elements appended to their ends.
```xml
<AerodromeWindShear>
    <runway></runway>
    <extension></extension>
    <extension></extension>
</AerodromeWindShear>
```

With so many places to include supplementary or non-Annex 3 content in the IWXXM document, there is considerable freedom as to where the additional information can appear. However, as the producer of the IWXXM documents, the decisions should not be arbitrary and common sense should be the guide in narrowing down which IWXXM complex type needs to contain the additional data.

For instance, if the aerodrome observer measures a cloud base height that, during the measurement period, varies significantly around a mean value, then the CloudLayerType is likely the most logical placement of such information within the IWXXM document. Alternatively, some supplemental data may not be good candidates for inclusion into one of the specialized complex types.  An example would be to indicate a loss of information due to a sensor or instrumentation failure.  In such cases, the failed sensor or instrument can be reported in the **\<extension\>** element at the end of the MeteorologicalAerodromeObservationType or METARType.

Now supposing that you've identified which IWXXM complex types will contain the supplemental or non-Annex 3 content, the next objective is to write the XML complex type(s) needed to encode these data.