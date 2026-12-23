# **Consolidated Changelog**

This changelog provides an overview of the changes incorporated in StatDCAT-AP 3.0.0. A complete list of the issues closed with this release is accessible on [GitHub](https://github.com/SEMICeu/StatDCAT-AP/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%3A3.0.0).

# **Editorial changes**
- Updated statdcatap prefix
- Added information on working groups
- Added missing prefixes to the overview and prefix tables
- Changed SDMX to SDMx
- Fixed broken URLs [#35](https://github.com/SEMICeu/StatDCAT-AP/issues/35)
- Updated the Related work section, including the description of SDMx, SIMS, DDI-CDI and RDF Data Cube, and added a subsection on the Cross-Domain Interoperability Framework (CDIF) [#29](https://github.com/SEMICeu/StatDCAT-AP/issues/29)
- Removed outdated material from StatDCAT-AP 1.0.1, including the objectives and roadmap, the DCAT and DCAT-AP material in Related Work, and parts of background
- Removed duplicated text in the Scope of the application profile
- Updated editorial roles, stewardship, chairs and acknowledgments
- Issue [DCAT-AP#482](https://github.com/SEMICeu/DCAT-AP/issues/482), `High Value datasets` changed to `High-Value datasets` 
- Clarified that StatDCAT-AP 3.0.0 extends DCAT-AP 3.0.1 and updated the corresponding reference
- Updated the SDMx-to-StatDCAT-AP mapping documentation [#33](https://github.com/SEMICeu/StatDCAT-AP/issues/33)
- Updated the Abstract, Introduction, Background, Terminology, and use cases [#34](https://github.com/SEMICeu/StatDCAT-AP/issues/34) to reflect the current statistical data publication and harvesting context
- Corrected RDF and XML examples, including resource identifiers, Turtle syntax, language tags, and temporal coverage

  
## **Data model adaptations**
- Aligned the application profile with DCAT 3 and documented the replacement of dct:hasVersion, dct:isVersionOf and owl:versionInfo with dcat:hasVersion, dcat:isVersionOf and dcat:version
- Updated the usage note for `statistical unit of measurement` [#9](https://github.com/SEMICeu/StatDCAT-AP/issues/9)
- Updated the definition and usage note for `number of data series` [#11](https://github.com/SEMICeu/StatDCAT-AP/issues/11), and added an example
- Added usage guidelines for `Dataset Series` [#13](https://github.com/SEMICeu/StatDCAT-AP/issues/13), and added the `documentation` and `theme` properties, added `DatasetSeries.inseries` to support nested Dataset Series
- Added a usage note on `Dataset.source` and an example showing how to link a dervied table to its source multidimensional dataset [#18](https://github.com/SEMICeu/StatDCAT-AP/issues/18)
- Added `adms:status` to Dataset and Dataset Series [#26](https://github.com/SEMICeu/StatDCAT-AP/issues/26) and specified the EU Dataset Status controlled vocabulary
- Added `statdcatap:Dataflow` as a subclass of `dcat:Catalog`, with its properties and a worked example [#24](https://github.com/SEMICeu/StatDCAT-AP/issues/24)
- Updated provider conformance to explicitly require descriptions of Dataflows and Dataset Series, including their mandatory properties, when instances of those classes are present 
- Added `Dataset.dataStructureDefinition` [#21](https://github.com/SEMICeu/StatDCAT-AP/issues/21)
- Added `Dataset.measure` [#19](https://github.com/SEMICeu/StatDCAT-AP/issues/19)
- Added `Standard.conformsTo` to identify the specification a linked schema follows [#25](https://github.com/SEMICeu/StatDCAT-AP/issues/25), and added examples using Croissant, CSVW, and JSON Schema
- Added guidance on usaging CSV on the Web (CSVW) to document statistical CSV datasets [#17](https://github.com/SEMICeu/StatDCAT-AP/issues/17)
- Added support for linking metadata report to Dataset and Dataflow [#28](https://github.com/SEMICeu/StatDCAT-AP/issues/28), and added an example using `foaf:page` to link to the report and `dct.conformsTo` to identfy the specirication it follows
- Added `Dataset.replaces` and `DatasetSeries.replaces` to further support [#26](https://github.com/SEMICeu/StatDCAT-AP/issues/26)
- Added a recommendation to use one Dataset description for both StatDCAT-AP and DCAT-AP HVD metadata when a statistical dataset qualifies as a High-Value Dataset [#22](https://github.com/SEMICeu/StatDCAT-AP/issues/22)
- Updated the usage note for Dataset `quality annotation` (dqv:hasQualityAnnotation) to distinguish specific quality statements, certificates and feedback from full reference metadata or quality reports [#32](https://github.com/SEMICeu/StatDCAT-AP/issues/32).
- Fixed the generated JSON-LD context by removing the xsd: prefix from the display labels for decimal, duration, hexBinary, integer and nonNegativeInteger. [#506](https://github.com/SEMICeu/DCAT-AP/issues/506)

## **SHACL changes**
- Removed `rdfs:Resource` class checks for Data Service endpoint URLs and Distribution access and download URLs.
- Added datatype checks for temporal literal properties: `xsd:gYear`, `xsd:gYearMonth`, `xsd:date`, or `xsd:dateTime`.
