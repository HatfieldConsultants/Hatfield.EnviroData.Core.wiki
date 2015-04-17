***This document covers the loading of [ESDAT ELDF](http://www.esdat.net/Lab_Specifications.aspx) data into the [ODM2](https://github.com/UCHIC/ODM2) schema. It is subject to change as the validity of the mapping will need to be verified over multiple iterations***

The ESDAT format includes a sample file and a chemistry file. The sample file refers to the sample collected by a field crew on a site; the chemistry file refers to the various specimen in the sample analysed by a laboratory. This document is structured as to go through each entity in the ODM and relate its columns to the data in the aforementioned documents.

# Required ODM2 Schemas #

The following ODM2 schemas are required to load an ESDAT file:

- ODM2Core
- ODM2DataQuality
- ODM2ExtensionProperties
- ODM2SamplingFeatures
- ODM2Results
- ODM2Annotations
- ODM2CV 

The CVs are available here: http://vocabulary.odm2.org/resulttype/

# Assumptions

The process described below assumes that there are separate systems (not described here) that allow the management of the following, as each of those may apply to multiple values:
* Sampling sites/locations
* Sampling methods; 
* Organizations and people (together); 
* Units;
* Variables;
* Processing Levels; and
* .. potentially other entities.

# Importer Process to bring ESDAT data file into ODM2

* The importer needs to perform two functionalities: 
- It must first check whether a record tied to the entities mentioned above already exists or not
- New data can then be appropriately extracted and written to the database.

## SamplingFeatures:

-Description: Information about sampling features on which observations are made. Generally, two records should be added: one for the top-level sampling feature (i.e. site), and another for the actual specimen
-Justification: This information is relevant to the result

ODM2Core.SamplingFeatures.SamplingFeatureUUID:  
- Field_ID, or a reference to Results.UUID    

ODM2Core.SamplingFeatures.SamplingFeatureTypeCV:  
- 'site', or 'specimen'       

ODM2Core.SamplingFeatures.SamplingFeatureCode: 
- default to ''      

ODM2Core.SamplingFeatures.SamplingFeatureName: 
- NULL, or obtain from COC or default to '', or Specimen_name    

ODM2Core.SamplingFeatures.SamplingFeatureDescription:  
- obtain from CoC, or default to NULL  
    
ODM2Core.SamplingFeatures.SamplingFeatureGeoTypeCV:  
- NULL     

ODM2Core.SamplingFeatures.FeatureGeometry:  
- NULL      

ODM2Core.SamplingFeatures.Elevation_m:  
- NULL, or Depth 

ODM2Core.SamplingFeautres.ElevationDatumCV:  
- NULL      

## Specimen

-Description: Specimens are equivalent to "samples"
-Justification: Important information for interpretation of results

ODM2SamplingFeatures.Specimens.SamplingFeatureID:
- References SamplingFeatures.SamplingFeatureUUID  
 
ODM2SamplingFeatures.Specimens.SpecimenTypeCV:
- Obtain from CoC (e.g., aquatic sample, core, etc.), or default to 'individualSample'  
 
ODM2SamplingFeatures.Specimens.SpecimenMediumCV:
- Obtain from CoC (i.e. water, sediment, etc.), or default to 'LiquidAqueous'
  
ODM2SamplingFeatures.Specimens.IsFieldSpecimen:
- default to 'true'
   

## Sites

-Description: Specimens are typically collected at a Site
-Justification: We need to store site records as multiple samples might be collected at the same site

Set ODM2SamplingFeatures.Sites.SamplingFeautureID:
- References SamplingFeatures.SamplingFeatureUUID 
    
Set ODM2SamplingFeatures.Sites.SiteTypeCV:
- Obtain from CoC, or default to 'Unknown'  
    
Set ODM2SamplingFeatures.Sites.Latitude:
- Obtain from CoC, or default to -1.79E+308 
    
Set ODM2SamplingFeatures.Sites.Longitude:
- Obtain from CoC, or default to -1.79E+308
    
Set ODM2SamplingFeatures.Sites.SpatialReferenceID:
- (Foreign key identifier for the Spatial Reference System that describes the latitude and longitude coordinates)   
    

## Methods

-Description: The procedure used to perform an action
-Justification: Methods need to be stored as it might be used multiple times and is necessary in the context of an analysis

ODM2.Methods.MethodID:  
- Identity column

ODM2.Methods.MethodTypeCV:  
- 'fieldActivity' when making a site visit, 'specimenAnalysis' when the lab analyses a sample  

ODM2.Methods.MethodCode:  
- obtain from CoC or default to ''  

Set ODM2.Methods.MethodName:  
- Default to 'Sample Collection', or Method_Name   

Set ODM2.Methods.MethodDescription:  
- NULL  

ODM2.Methods.MethodLink:  
- NULL 

ODM2.Methods.OrganizationID:
- NULL, or Organizations.OrganizationID

## Organizations

-Description: A group of people (lab, company, etc) such as Hatfield, ALS. There may often be multiple organizations involved with each dataset 
-Justification: It is useful to know who performed an action for accountability purposes

ODM2Core.Organizations.OrganizationID:  
- Identity column

ODM2Core.Organizations.OrganizationTypeCV:  
- 'Company', or 'Analytical laboratory' depending on whether related to a site visit or sample collection action

ODM2Core.Organizations.OrganizationCode:  
- First 3 letters of Org Name  

ODM2Core.Organization.OrganizationName:  
- Lab_Name, get from CoC or default to '' 

ODM2Core.Organization.OrganizationDescription:  
- NULL

ODM2Core.Organization.OrganizationLink:  
- NULL

ODM2Core.Organization.ParentOrganizationID:  
- NULL


## People

-Description: Individuals that perform actions.
-Justification: It may be important to know who performed sampling or analysis work (for accountability purposes)

ODM2Core.People.PersonID:  
- Identity Column

ODM2Core.People.PersonFirstName:  
- Obtain from CoC, or default to ‘’ 

ODM2Core.People.PersonMiddleName:
- NULL

ODM2Core.People.PersonLastName: 
- Obtain from CoC, or default to ‘’  

## Affiliations

-Description: Used to link people to organizations
-Justification: To see which 'People' belong to what 'Organizations'  

ODM2Core.Affiliations.AffiliationID:  
- Identity column

ODM2Core.Affiliations.PersonID:  
- People.PersonID

ODM2Core.Affiliations.OrganizationID:  
- Organization.OrganizationID (might vary depending on Sample or Chemistry file context)

ODM2Core.Affiliations.IsPrimaryOrganizationContact:   
- NULL

ODM2Core.Affiliations.AffiliationStartDate:   
- Obtain from CoC, or if unavailable DateTime.Now 

ODM2Core.Affiliations.AffiliationEndDate:   
- NULL

ODM2Core.Affiliations.PrimaryPhone:  
- NULL  
 
ODM2Core.Affiliations.PrimaryEmail:  
- Obtain from CoC, or default to ''

ODM2Core.Affiliations.PrimaryAddress:  
- NULL

ODM2Core.Affiliations.PersonLink:  
- NULL  

## Actions

-Description: Actions are performed by people and may have a result
-Justification: The fundamental Action type associated with an observation is an "Observation act," but there are other Action types that may generate Results. Two records may be extracted for every dataset that is imported, and actions will be stored as they will most likely apply to all datasets

ODM2.Actions.ActionID:  
- Identity column  

ODM2.Actions.ActionTypeCV:  
- 'specimenCollection', 'specimenAnalysis'

ODM2.Actions.BeginDateTime:  
- Sampled_Date_Time 

ODM2.Actions.EndDateTime:  
- NULL

ODM2.Actions.EndDateTimeUTCOffset:  
- NULL

ODM2.Actions.ActionDescription:   
- NULL

ODM2.Actions.ActionFileLink:    
- NULL  

## Action By

ODM2.ActionBy.BridgeID:  
- Primary key for a bridge table, enabling many-to-many joins. ??

ODM2.ActionBy.ActionID:  
- Actions.ActionID

ODM2.ActionBy.AffiliationID:  
- Affiliations.AffiliationID

ODM2.ActionBy.IsActionLead:  
- true

ODM2.ActionBy.RoleDescription:  
- NULL

## Feature Actions

-Description/Justification: Provides flexible linkage between Actions and the SamplingFeatures on which or at which they were performed

ODM2Core.FeatureActions.FeatureActionID:  
- Identity column  

ODM2Core.FeatureActions.SamplingFeatureID:  
- SamplingFeatures.SamplingFeatureUUID  

ODM2Core.FeatureActions.ActionID:  
- Actions.ActionID  

## Results 

-Description: The result of an action

ODM2Core.Results.ResultID: 
- Identity column

ODM2Core.Results.ResultUUID: 
- SampleCode

ODM2Core.Results.FeatureActionID:  
- FeatureActions.FeatureActionID

ODM2Core.Results.ResultTypeCV: 
- 'measurement' 

ODM2Core.Results.VariableID:
- Variable.VariableID

ODM2Core.Results.UnitsID:
- Units.UnitID

ODM2Core.Results.TaxonomicClassifierID: 
- NULL

ODM2Core.Results.ProcessingLevelID: 
- ProcessingLevel.ProcessingLevelID

ODM2Core.Results.ResultDateTime: 
- NULL

ODM2Core.Results.ValidDateTime:  
- NULL

ODM2Core.Results.ValidDateTimeUTCOffset:   
- NULL

ODM2Core.Results.StatusCV:  
- NULL

ODM2Core.Results.SampledMediumCV:  
- Matrix_Type, obtain from COC, or default to 'liquidAqueous' 

ODM2Core.Results.ValueCount: 
- 1 ??

## Result Extension Properties

-Description: Result extension properties  
-Justification: Necessary for additional data that doesn't fit anywhere else. Create a record for La  

ODM2ExtensionProperties.ResultExtensionPropertyValues.BridgeID:   
- ??

ODM2ExtensionProperties.ResultExtensionPropertyValues.ResultID:  
- Lab_Sample_ID , Lab_Report_Number  

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyID:  
- Result.ResultUUID

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyValue:  
- Property.PropertyID

## Extension Properties - Lab Sample Id

ODM2.Property.PropertyID:
- Identity column  

ODM2.Property.PropertyName:
- 'Lab Sample ID'

ODM2.Property.PropertyDescription:
- NULL

ODM2.Property.PropertyDataTypeCV:
- 'integer'

## Extension Properties - Lab Report Number

ODM2.Property.PropertyID:
- Identity column  

ODM2.Property.PropertyName:
- 'Lab Report Number'

ODM2.Property.PropertyDescription:
- NULL

ODM2.Property.PropertyDataTypeCV:
- 'integer'

## Sampling Feature Extensions

-Description: Additional information for sampling features
-Justification: Necessary for fields that don't fit in another table, such as sample_type

ODM2ExtensionProperties.ResultExtensionPropertyValues.BridgeID:   
- ??

ODM2ExtensionProperties.ResultExtensionPropertyValues.SamplingFeatureID:  
- SamplingFeature.SamplingFeatureUUID

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyID:  
- Property.PropertyID

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyValue:  
- Sample_Type

## Result Annotations

-Description: annotations are needed to add comments to certain result values

Annotations.ResultAnnotations.BridgeID:  
- ??

Annotations.ResultAnnotations.ResultID:  
- Result.ResultUUID

Annotations.ResultAnnotations.AnnotationID:  
- Annotations.AnnotationID

Annotations.ResultAnnotations.BeginDateTime:  
- Sample_Date_Time

Annotations.ResultAnnotations.EndDateTime:  
- default to DateTime.Now ??

## Annotations

-Justification: needed for data that doesn't fit anywhere else, such as comments, lab_comments. 2 records should be created.

Annotations.Annotations.AnnotationID:  
- Identity column

Annotations.Annotations.AnnotationTypeCV:    
- 'resultAnnotation' ??  

Annotations.Annotations.AnnotationCode:  
- NULL

Annotations.Annotations.AnnotationText:  
- Lab_Comments, Comments

Annotations.Annotations.AnnotationDateTime:  
- NULL

Annotations.Annotations.AnnotationUTCOffset:  
- NULL

Annotations.Annotations.AnnotatorID:  
- NULL
  
Annotations.Annotations.CitationID:  
- NULL
 
## Units

-Description: Units of measure
-Justification: Units can be stored in the database, as they are reusable for various datasets

ODM2Core.Units.UnitsID:  
- Identity column

ODM2Core.Units.UnitsTypeCV :  
- Result_Unit

ODM2Core.Units.UnitsAbbreviation:   
- Take first 2 2 letters of column below

ODM2Core.Units.UnitsName:   
- Result_Unit

ODM2Core.Units.UnitsLink:   
- NULL 

## Processing Levels

-Description: Levels to which data have been quality controlled
-Justification: data relevant to the analysis

ODM2Core.ProcessingLevels.ProcessingLevelID:  
- Identity column
    
ODM2Core.ProcessingLevels.ProcessingLevelCode:  
- auto-incrementing column
    
ODM2Core.ProcessingLevels.Definition:  
- NULL
   
ODM2Core.ProcessingLevels.Explanation:  
- NULL
    

## Variables

-Description: What was observed
-Justification: Crucial information for result interpretation and analysis. Many records can be created for every import, and stored for future use with othe datasets.

ODM2Core.Variables.VariableID:
- ChemCode   

ODM2Core.Variables.VariableTypeCV:  
- 'Chemistry'/'WaterQuality'/'Hydrology'/'Unknown' ??
   
ODM2Core.Variables.VariableCode:  
- default to ''
     
ODM2Core.Variables.VaribleNameCV:  
- OriginalChemName
     
ODM2Core.Variables.VariableDefinition:  
- NULL 
    
ODM2Core.Variables.SpeciationCV:  
- 'notApplicable' 
     
ODM2Core.Variables.NoDataValue:  
- -9999 
     

## RelatedFeatures:

-Description: Enables specifying relationships among Features (e.g., workflows, etc.)
-Justification: Necessary to make sense of data. Create 2 records, for parent and child respectively

ODM2SamplingFeatures.RelatedFeatures.RelationID
- Identity column

ODM2SamplingFeatures.RelatedFeatures.SamplingFeatureID:  
- SamplingFeature.SamplingFeatureUUID
 
ODM2SamplingFeatures.FeatureParents.RelationshipTypeCV: 
- 'IsParentOf', 'IsChildOf'  
 
ODM2SamplingFeatures.FeatureParents.RelatedFeatureID: 
- Parent_Sample 

ODM2SamplingFeatures.FeatureParents.SpatialOffsetID: 
- NULL 
    

## Related Actions

-Description: Enables specifying relationships among Actions (e.g., workflows, etc.)
-Justification: Needed to make sense of data

The "Sample collection" Activities are related to the "Sample analysis" Actions and I want to store that relationship. So, I need to relate them in the ODM2Core.RelatedActions table.

ODM2Core.RelatedActions.RelationID:  
- Auto-incrementing identity column

ODM2Core.RelatedActions.ActionID:  
- Action.ActionID
    
ODM2Core.RelatedActions.RelationshipTypeCV:  
- 'isParentOf', 'isChildOf' ??
    
ODM2Core.RelatedActions.RelatedActionID:  
- Action.ActionID (of the related action)
    

## MeasurementResults for Sample-based Results

-A single data value resulting from a sample analysis.
-Justification: Result qualities of measurement

Add the records for each Measurement Result to the MeasurementResults table.

ODM2Results.MeasurementResults.ResultID:  
- Result.ResultUUID
    
ODM2Results.MeasurementResults.XLocation:  
- NULL

ODM2Results.MeasurementResults.XLocationUnitsID :  
- NULL

ODM2Results.MeasurementResults.YLocation:  
- NULL

ODM2Results.MeasurementResults.YLocationUnitsID:  
- NULL

ODM2Results.MeasurementResults.ZLocation:  
- NULL  

ODM2Results.MeasurementResults.ZLocationUnitsID:  
- NULL
    
ODM2Results.MeasurementResults.SpatialReferenceID:  
- NULL
    
ODM2Results.MeasurementResults.CensorCodeCV:  
- 'greaterThan'/'lessThan'/'nonDetect'/'notCensored'/'presentButNotQuantified' ??
   
ODM2Results.MeasurementResults.QualityCodeCV:  
- 'bad'/'good'/'marginal'/'none'/'unknown' ??

ODM2Results.MeasurementResults.AggregationStatisticCV:
- 'average'/'bestEasySystematicEstimator'/'categorical'/'constantOverInterval'/'continuous'/'cumulative'/'incremental'/'maximum'/'median'/'minimum'/'mode'/'sporadic'/'standardDeviation'/'unknown'/'variance' ??
  
ODM2Results.MeasurementResults.TimeAggregationInterval:  
- ??
    
ODM2Results.MeasurementResults.TimeAggregationIntervalUnitsID:  
- ??
    

## MeasurementResultValues for Sample-based Results


ODM2Results.MeasurementResultValues.ValueID:  
- Identity column
    
ODM2Results.MeasurementResultValues.ResultID:  
- MeasurementResult.ResultID
    
ODM2Results.ResultValues.DataValue:  
- Chemistry File --> Result
    
ODM2Results.ResultValues.ValueDateTime:  
- Analysed_Date  

ODM2Results.ResultValues.ValueDateTimeUTCOffset:  
- ??
    


## Adding records to the ODM2Annotations.MeasurementResultValueAnnotations table:

ODM2Annotations.MeasurementResultValueAnnotations.BridgeID:  
- NULL

ODM2Annotations.MeasurementResultValueAnnotations.ValueID:  
- MeasurementResultValues.ValueID
   
ODM2Annotations.MeasurementResultValueAnnotations.AnnotationID:  
- Annotation.AnnotationID
     


## Data Quality

-Description: Information about the quality of observations
-Justification: Necessary information for interpretation and analysis, create 2 records (LCL and EQL)

ODM2.DataQuality.DataQualityID:  
- Identity column
   
ODM2.DataQuality.DataQualityTypeCV:  
- 'MethodDetectionLimit'  
- 'LowerConfidenceLimit'  

ODM2.DataQuality.DataQualityCode:  
- ECL 
- LCL
- EQL   

ODM2.DataQuality.DataQualityValue:  
- UCL
- LCL
- EQL 

ODM2.DataQuality.DataQualityValueUnitsID:  
- EQL_Units 

ODM2.DataQuality.DataQualityDescription:  
- NULL
   
ODM2.DataQuality.DataQualityLink:  
- NULL  

## DataSets

-Description: Enables grouping of results into a larger dataset
-Justification:

ODM2.DataSets.DataSetID:
- Identity column

ODM2.DataSets.DataSetUUID:
-  SDG ??

ODM2.DataSets.DataSetTypeCV:
- 'multiTimeSeries'/'multiVariableSpecimenMeasurements'/'other'/'singleTimeSeries'/'specimenTimeSeries' ??

ODM2.DataSets.DataSetCode:
- default to ''   

ODM2.DataSets.DataSetTitle:
- Obtain from CoC, or default to '' 

ODM2.DataSets.DataSetAbstract:
- default to '' 

## DataSet Results

ODM2.DataSetsResults.BridgeID  
- NULL

ODM2.DataSetsResults.DataSetID  
- DataSet.DataSetID

ODM2.DataSetsResults.ResultID  
- Result.ResultID