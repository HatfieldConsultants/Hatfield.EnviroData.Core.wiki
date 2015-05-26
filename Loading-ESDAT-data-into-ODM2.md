***This document aims to explain the required mapping of [ESDAT ELDF](http://www.esdat.net/Lab_Specifications.aspx) data into an [ODM2](https://github.com/UCHIC/ODM2) schema, entity-by-entity. It is subject to change as the validity of the mapping will need to be verified over multiple iterations***

# Mapping Diagram #

The following diagram shows the mapping from ESDAT to ODM2.

![](https://cloud.githubusercontent.com/assets/4367787/7825611/c450f894-03c3-11e5-9480-4922c1730896.jpg)

# Required ODM2 Schemas #

The importer requires a database with the following [schemas](http://uchic.github.io/ODM2/schemas/ODM2_Current/diagrams/index.html):

- ODM2Core
- ODM2DataQuality
- ODM2ExtensionProperties
- ODM2SamplingFeatures
- ODM2Results
- ODM2Annotations
- ODM2CV 

The various CV terms used in the ODM2CV schema are listed here: http://vocabulary.odm2.org/


# Importer Process

ESDAT Data comes in the form of a two CSV files (Sample and Chemistry files), as well as an XML header file containing general information.

### The importer needs to perform two tasks: 
Certain entities need to be managed by a separate application; this separate application should find partially provided records and parse these to be merged into existing records or gather more information, as needed.

This applies to Sites, as well as the following:

- Sampling methods; 
- Organizations and people (together); 
- Units;
- Variables;
- Processing Levels; and
- .. potentially other entities

Once this process is completed, data can then be parsed and appropriately extracted from the datasets, and then written to the database.


____

## SamplingFeatures

Description: Information about sampling features on which observations are made. Generally, two records should be added: one for the top-level sampling feature (i.e. site), and another for the actual specimen

Justification: This information is relevant to the result

Namespace: ODM2Core.SamplingFeatures

| ODM2 Column                | Mapping                                                     |
|----------------------------|-------------------------------------------------------------|
| SamplingFeatureUUID        | Field_ID, or a reference to Results.UUID                    |
| SamplingFeatureTypeCV      | 'site', or 'specimen'                                       |
| SamplingFeatureCode        | default to ''                                               |
| SamplingFeatureName        | NULL, or obtain from COC or default to '', or Specimen_name |
| SamplingFeatureDescription | obtain from CoC, or default to NULL                         |
| SamplingFeatureGeoTypeCV   | NULL                                                        |
| FeatureGeometry            | NULL                                                        |
| Elevation_m                | NULL, or Depth                                              |
| ElevationDatumCV           | NULL                                                        |


## Specimen (ODM2SamplingFeatures.Specimens)

_Description: Specimens are equivalent to "samples"  
Justification: Mandatory information for interpretation of results_

| ODM2 Column       | Mapping                                                                              |
|-------------------|--------------------------------------------------------------------------------------|
| SamplingFeatureID | References SamplingFeatures.SamplingFeatureUUID                                      |
| SpecimenTypeCV    | Obtain from CoC (e.g., aquatic sample, core, etc.), or default to 'individualSample' |
| SpecimenMediumCV  | Obtain from CoC (i.e. water, sediment, etc.), or default to 'LiquidAqueous'          |
| IsFieldSpecimen   | default to 'true'                                                                    |


## Sites (ODM2SamplingFeatures.Sites)

_-Description: Specimens are typically collected at a Site  
-Justification: We need to store site records as multiple samples might be collected at the same site_

| ODM2 Column        | Mapping                                         |
|--------------------|-------------------------------------------------|
| SamplingFeautureID | References SamplingFeatures.SamplingFeatureUUID |
| SiteTypeCV         | Obtain from CoC, or default to 'Unknown'        |
| Latitude           | Obtain from CoC, or default to -1.79E+308       |
| Longitude          | Obtain from CoC, or default to -1.79E+308       |
| SpatialReferenceID | (Foreign key that describes the coordinates)    |


## Methods (ODM2.Methods)

_-Description: The procedure used to perform an action  
-Justification: Methods need to be stored as they might be used multiple times_

| ODM2 Column       | Mapping                                                           |
|-------------------|-------------------------------------------------------------------|
| MethodID          | Identity column                                                   |
| MethodTypeCV      | 'fieldActivity' for a site visit, 'specimenAnalysis' for a sample |
| MethodCode        | obtain from CoC or default to ''                                  |
| MethodName        | Default to 'Sample Collection', or Method_Name                    |
| MethodDescription | NULL                                                              |
| MethodLink        | NULL                                                              |
| OrganizationID    | NULL, or Organizations.OrganizationID                             |


## Organizations (ODM2Core.Organizations)

_-Description: A group of people (lab, company, etc) such as Hatfield, ALS. There may often be multiple organizations involved with each dataset  
-Justification: It is useful to know who performed an action for accountability purposes_

| ODM2 Column             | Mapping                                 |
|-------------------------|-----------------------------------------|
| OrganizationID          | Identity column                         |
| OrganizationTypeCV      | 'Company', or 'Analytical laboratory'   |
| OrganizationCode        | First 3 letters of Org Name             |
| OrganizationName        | Lab_Name, get from CoC or default to '' |
| OrganizationDescription | NULL                                    |
| OrganizationLink        | NULL                                    |
| ParentOrganizationID    | NULL                                    |


## People (ODM2Core.People)

_-Description: Individuals that perform actions.  
-Justification: It may be important to know who performed sampling or analysis work (for accountability purposes)_

| ODM2 Column      | Mapping                           |
|------------------|-----------------------------------|
| PersonID         | Identity Column                   |
| PersonFirstName  | Obtain from CoC, or default to ‘’ |
| PersonMiddleName | NULL                              |
| PersonLastName   | Obtain from CoC, or default to ‘’ |


## Affiliations (ODM2Core.Affiliations)

_-Description: Used to link people to organizations  
-Justification: To see which 'People' belong to what 'Organizations'_ 

| ODM2 Column                  | Mapping                                                 |
|------------------------------|---------------------------------------------------------|
| AffiliationID                | Identity column                                         |
| PersonID                     | People.PersonID                                         |
| OrganizationID               | Organization.OrganizationID (may vary based on context) |
| IsPrimaryOrganizationContact | NULL                                                    |
| AffiliationStartDate         | Obtain from CoC, or if unavailable DateTime.Now         |
| AffiliationEndDate           | NULL                                                    |
| PrimaryPhone                 | NULL                                                    |
| PrimaryEmail                 | Obtain from CoC, or default to ''                       |
| PrimaryAddress               | NULL                                                    |
| PersonLink                   | NULL                                                    |


## Actions

Description: Actions are performed by people and may have a result  

Justification: The fundamental Action type associated with an observation is an "Observation act," but there are other Action types that may generate Results. Two records may be extracted for every dataset that is imported, and actions will be stored as they will most likely apply to all datasets

Namespace: ODM2.Actions

| ODM2 Column          | Map                                    | Implement | Unit Test | Verify |
|----------------------|----------------------------------------|-----------|-----------|--------|
| ActionID             | Identity column                        | ✔         | ✔         |        |
| ActionTypeCV         | specimenCollection, 'specimenAnalysis' |           |           |        |
| BeginDateTime        | Sampled_Date_Time                      |           |           |        |
| EndDateTime          | NULL                                   | ✔         | ✔         |        |
| EndDateTimeUTCOffset | NULL                                   | ✔         | ✔         |        |
| ActionDescription    | NULL                                   | ✔         | ✔         |        |
| ActionFileLink       | NULL                                   | ✔         | ✔         |        |

## Action By

Namespace: ODM2.ActionBy

| ODM2 Column     | Mapping                                                         |
|-----------------|-----------------------------------------------------------------|
| BridgeID        | Primary key for a bridge table, enabling many-to-many joins. ?? |
| ActionID        | Actions.ActionID                                                |
| AffiliationID   | Affiliations.AffiliationID                                      |
| IsActionLead    | true                                                            |
| RoleDescription | NULL                                                            |


## Feature Actions (ODM2Core.FeatureActions)

_-Description/Justification: Provides flexible linkage between Actions and the SamplingFeatures on which or at which they were performed_

| ODM2 Column       | Mapping                               | Implemented | Verified |
|-------------------|---------------------------------------|-------------|----------|
| FeatureActionID   | Identity column                       |      ✔      |          |
| SamplingFeatureID | SamplingFeatures. SamplingFeatureUUID |             |          |
| ActionID          | Actions.ActionID                      |      ✔      |          |

## Results (ODM2Core.Results)

_-Description: The result of an action_

| ODM2 Column            | Mapping                                                     |
|------------------------|-------------------------------------------------------------|
| ResultID               | Identity column                                             |
| ResultUUID             | SampleCode                                                  |
| FeatureActionID        | FeatureActions.FeatureActionID                              |
| ResultTypeCV           | 'measurement'                                               |
| VariableID             | Variable.VariableID                                         |
| UnitsID                | Units.UnitID                                                |
| TaxonomicClassifierID  | NULL                                                        |
| ProcessingLevelID      | ProcessingLevel.ProcessingLevelID                           |
| ResultDateTime         | NULL                                                        |
| ValidDateTime          | NULL                                                        |
| ValidDateTimeUTCOffset | NULL                                                        |
| StatusCV               | NULL                                                        |
| SampledMediumCV        | Matrix_Type, obtain from COC, or default to 'liquidAqueous' |
| ValueCount             | 1 ??                                                        |


## Result Extension Properties (ODM2ExtensionProperties.ResultExtensionPropertyValues)

_-Description: Result extension properties  
-Justification: Necessary for additional data that doesn't fit anywhere else._ 

| ODM2 Column   | Mapping                           |
|---------------|-----------------------------------|
| BridgeID      | ?                                 |
| ResultID      | Lab_Sample_ID , Lab_Report_Number |
| PropertyID    | Result.ResultUUID                 |
| PropertyValue | Property.PropertyID               |


## Extension Properties - Lab Sample Id (ODM2.Property)

| ODM2 Column         | Mapping         |
|---------------------|-----------------|
| PropertyID          | Identity column |
| PropertyName        | 'Lab Sample ID' |
| PropertyDescription | NULL            |
| PropertyDataTypeCV  | 'integer'       |


## Extension Properties - Lab Report Number (ODM2.Property)

| ODM2 Column         | Mapping             |
|---------------------|---------------------|
| PropertyID          | Identity column     |
| PropertyName        | 'Lab Report Number' |
| PropertyDescription | NULL                |
| PropertyDataTypeCV  | 'integer'           |


## Sampling Feature Extensions (ODM2ExtensionProperties.ResultExtensionPropertyValues)

_-Description: Additional information for sampling features  
-Justification: Necessary for fields that don't fit in another table, such as sample_type_

| ODM2 Column       | Mapping                             |
|-------------------|-------------------------------------|
| BridgeID          | ?                                   |
| SamplingFeatureID | SamplingFeature.SamplingFeatureUUID |
| PropertyID        | Property.PropertyID                 |
| PropertyValue     | Sample_Type                         |


## Result Annotations (Annotations.ResultAnnotations)

_-Description: annotations are needed to add comments to certain result values_

| ODM2 Column   | Mapping                    |
|---------------|----------------------------|
| BridgeID      | ?                          |
| ResultID      | Result.ResultUUID          |
| AnnotationID  | Annotations.AnnotationID   |
| BeginDateTime | Sample_Date_Time           |
| EndDateTime   | default to DateTime.Now ?? |


## Annotations

Description: a table to store additional textual information  

Justification: needed for data that doesn't fit anywhere else, such as comments, lab_comments. 2 records should be created.

Namespace: Annotations.Annotations

| ODM2 Column         | Mapping                | Implemented | Verified |
|---------------------|------------------------|:-----------:|:--------:|
| AnnotationID        | Identity column        |      ✔      |          |
| AnnotationTypeCV    | 'resultAnnotation'     |      ✔      |          |
| AnnotationCode      | NULL                   |      ✔      |          |
| AnnotationText      | Lab_Comments, Comments |             |          |
| AnnotationDateTime  | NULL                   |      ✔      |          |
| AnnotationUTCOffset | NULL                   |      ✔      |          |
| AnnotatorID         | NULL                   |      ✔      |          |
| CitationID          | NULL                   |      ✔      |          |
 
## Units (ODM2Core.Units)

_-Description: Units of measure  
-Justification: Units can be stored in the database, as they are reusable for various datasets_

| ODM2 Column       | Mapping                                |
|-------------------|----------------------------------------|
| UnitsID           | Identity column                        |
| UnitsTypeCV       | Result_Unit                            |
| UnitsAbbreviation | Take first 2 2 letters of column below |
| UnitsName         | Result_Unit                            |
| UnitsLink         | NULL                                   |


## Processing Levels (ODM2Core.ProcessingLevels)

_-Description: Levels to which data have been quality controlled  
-Justification: data relevant to the analysis_

| ODM2 Column         | Mapping                  |
|---------------------|--------------------------|
| ProcessingLevelID   | Identity column          |
| ProcessingLevelCode | auto-incrementing column |
| Definition          | NULL                     |
| Explanation         | NULL                     |


## Variables (ODM2Core.Variables)

_-Description: What was observed  
-Justification: Crucial information for result interpretation and analysis. Many records can be created for every import, and stored for future use with othe datasets_

| ODM2 Column        | Mapping          |
|--------------------|------------------|
| VariableID         | ChemCode         |
| VariableTypeCV     | 'Chemistry'      |
| VariableCode       | default to ''    |
| VaribleNameCV      | OriginalChemName |
| VariableDefinition | NULL             |
| SpeciationCV       | 'notApplicable'  |
| NoDataValue        | -9999            |
     

## RelatedFeatures (ODM2SamplingFeatures.RelatedFeatures)

_-Description: Enables specifying relationships among Features (e.g., workflows, etc.)  
-Justification: Necessary to make sense of data. Create 2 records, for parent and child respectively_

| ODM2 Column        | Mapping                             |
|--------------------|-------------------------------------|
| RelationID         | Identity column                     |
| SamplingFeatureID  | SamplingFeature.SamplingFeatureUUID |
| RelationshipTypeCV | 'IsParentOf', 'IsChildOf'           |
| RelatedFeatureID   | Parent_Sample                       |
| SpatialOffsetID    | NULL                                |


## Related Actions (ODM2Core.RelatedActions)

_-Description: Enables specifying relationships among Actions (e.g., workflows, etc.)  
-Justification: Needed to make sense of data_

The "Sample collection" Activities are related to the "Sample analysis" Actions and I want to store that relationship. So, I need to relate them in the ODM2Core.RelatedActions table.

| ODM2 Column        | Mapping                                 | Implemented | Verified |
|--------------------|-----------------------------------------|-------------|----------|
| RelationID         | Auto-incrementing identity column       |      ✔      |          |
| ActionID           | Action.ActionID                         |      ✔      |          |
| RelationshipTypeCV | 'isParentOf', 'isChildOf'               |             |          |
| RelatedActionID    | Action.ActionID (of the related action) |             |          |

## MeasurementResults for Sample-based Results (ODM2Results.MeasurementResults)

_-Description: A single data value resulting from a sample analysis.  
-Justification: Result properties of a measurement_

| ODM2 Column                    | Mapping           |
|--------------------------------|-------------------|
| ResultID                       | Result.ResultUUID |
| XLocation                      | NULL              |
| XLocationUnitsID               | NULL              |
| YLocation                      | NULL              |
| YLocationUnitsID               | NULL              |
| ZLocation                      | NULL              |
| ZLocationUnitsID               | NULL              |
| SpatialReferenceID             | NULL              |
| CensorCodeCV                   | 'notCensored'     |
| QualityCodeCV                  | 'unknown'         |
| AggregationStatisticCV         | 'unknown'         |
| TimeAggregationInterval        | ?                 |
| TimeAggregationIntervalUnitsID | ?                 |


## MeasurementResultValues for Sample-based Results (ODM2Results.MeasurementResultValues)

| ODM2 Column            | Mapping                    |
|------------------------|----------------------------|
| ValueID                | Identity column            |
| ResultID               | MeasurementResult.ResultID |
| DataValue              | Chemistry File --> Result  |
| ValueDateTime          | Analysed_Date              |
| ValueDateTimeUTCOffset | ?                          |


## Adding records to the ODM2Annotations.MeasurementResultValueAnnotations table (ODM2Annotations.MeasurementResultValueAnnotations)

| ODM2 Column  | Mapping                         |
|--------------|---------------------------------|
| BridgeID     | NULL                            |
| ValueID      | MeasurementResultValues.ValueID |
| AnnotationID | Annotation.AnnotationID         |


## Data Quality (ODM2.DataQuality)

_-Description: Information about the quality of observations  
-Justification: Necessary information for interpretation and analysis, create 2 records (LCL and EQL)_

| ODM2 Column             | Mapping                                        |
|-------------------------|------------------------------------------------|
| DataQualityID           | Identity column                                |
| DataQualityTypeCV       | 'MethodDetectionLimit', 'LowerConfidenceLimit' |
| DataQualityCode         | ECL, LCL, EQL                                  |
| DataQualityValue        | UCL, LCL, EQL                                  |
| DataQualityValueUnitsID | EQL_Units                                      |
| DataQualityDescription  | NULL                                           |
| DataQualityLink         | NULL                                           |


## DataSets (ODM2.DataSets)

_-Description: Enables grouping of results into a larger dataset  
-Justification:_

| ODM2 Column     | Mapping                           |
|-----------------|-----------------------------------|
| DataSetID       | Identity column                   |
| DataSetUUID     | SDG                               |
| DataSetTypeCV   | 'other'                           |
| DataSetCode     | default to ''                     |
| DataSetTitle    | Obtain from CoC, or default to '' |
| DataSetAbstract | default to ''                     |


## DataSet Results (ODM2.DataSetsResults)

| ODM2 Column | Mapping           |
|-------------|-------------------|
| BridgeID    | NULL              |
| DataSetID   | DataSet.DataSetID |
| ResultID    | Result.ResultID   |