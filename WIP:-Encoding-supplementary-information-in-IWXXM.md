## Introduction
Annex 3 to the Convention on International Civil Aviation allows for supplementary information to appear in the meteorological products described therein.  In addition, a number of member states have filed differences with the ICAO, indicating one or more deviations from the standards and recommended practices described for these products. The IWXXM data model accounts for these situations by providing **\<iwxxm:extension\>** elements in many of the schemas' complex XML types.  These extension elements allow member states to include non-Annex 3 and supplementary content in their IWXXM documents.  This wiki will show some real-world examples of **\<iwxxm:extension\>** use.

### The IWXXM \<extension\> elements
As mentioned in the introduction, the **\<extension\>** elements are optional and appear in many of complex XML types defined in the schemas.  The following table indicates which complex types contain the element.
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
