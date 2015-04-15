***This document covers the transformation of [ESDAT ELDF](http://www.esdat.net/Lab_Specifications.aspx) data to the [ODM2](https://github.com/UCHIC/ODM2) schema. It is subject to change as the validity of the mapping will need to be verified over multiple iterations***

The ESDAT format includes a sample file and a chemistry file. The sample file refers to the sample collected by a field crew on a site; the chemistry file refers to the various specimen in the sample analysed by a laboratory. This document is structured as to go through each entity in the ODM and relate its columns to the data in the aforementioned documents.

Required ODM2 Schemas

The following ODM2 schemas are required for the transformation:

- ODM2Core
- ODM2DataQuality
- ODM2ExtensionProperties
- ODM2SamplingFeatures
- ODM2Results
- ODM2Annotations
- ODM2CV 

The CVs are available here: http://vocabulary.odm2.org/resulttype/

## SamplingFeatures:

ODM2Core.SamplingFeatures.SamplingFeatureUUID:  
- Sample file --> Field_ID  
- Chemistry file --> Reference to Sample file's Results.UUID    

ODM2Core.SamplingFeatures.SamplingFeatureTypeCV:  
- Sample file --> 'site'/'waterQualityStation' ??   
- Chemistry file --> 'specimen'       

ODM2Core.SamplingFeatures.SamplingFeatureCode: 
- NOT NULL, 'A short but meaningful text identifier for the sampling feature.'      

ODM2Core.SamplingFeatures.SamplingFeatureName: 
- NULL, or 
- Sample file --> Site name (from CoC), or default to 'theSpecimenTypeIsUnknown'/individualSample' ??
- Chemistry file --> Specimen name    

ODM2Core.SamplingFeatures.SamplingFeatureDescription:  
- obtain from CoC, default to NULL  

    
ODM2Core.SamplingFeatures.SamplingFeatureGeoTypeCV:  
- NULL     

ODM2Core.SamplingFeatures.FeatureGeometry:  
- NULL      

ODM2Core.SamplingFeatures.Elevation_m:  
- NULL, or  
- Sample file --> Depth 

ODM2Core.SamplingFeautres.ElevationDatumCV:  
- NULL      

## Specimen

ODM2SamplingFeatures.Specimens.SamplingFeatureID:
- References SamplingFeatures.SamplingFeatureUUID  
 
ODM2SamplingFeatures.Specimens.SpecimenTypeCV:
- Obtain from CoC (e.g., aquatic sample, core, etc.), or default to 'theSpecimenTypeIsUnknown'/'individualSample'  ??  
 
ODM2SamplingFeatures.Specimens.SpecimenMediumCV:
- Obtain from CoC (i.e. water, sediment, etc.), or default to 'Unknown'/'LiquidAqueous' ??
  
ODM2SamplingFeatures.Specimens.IsFieldSpecimen:
- true
   

## Sites

Set ODM2SamplingFeatures.Sites.SamplingFeautureID:
- References SamplingFeatures.SamplingFeatureUUID 
    
Set ODM2SamplingFeatures.Sites.SiteTypeCV:
- Sample File --> Obtain from CoC, and match to a CV (http://mmisw.org/ont/odm2/SiteType), or if unavailable set to 'Unknown'  
    
Set ODM2SamplingFeatures.Sites.Latitude:
- Sample File --> Obtain from CoC, or default to 0 ??
    
Set ODM2SamplingFeatures.Sites.Longitude:
- Sample File --> Obtain from CoC, or default to 0 ??
    
Set ODM2SamplingFeatures.Sites.SpatialReferenceID:
- Sample File --> (Foreign key identifier for the Spatial Reference System that describes the latitude and longitude coordinates)   
    

## Methods

ODM2.Methods.MethodID:  
- Identity column

ODM2.Methods.MethodTypeCV:  
- Sample File --> 'Observation' (or 'Instrument Deployment') when making a site visit 
- Chemistry File --> 'SpecimenAnalysis' when the lab analyses a sample  

ODM2.Methods.MethodCode:  
- A text code identifiying the method (e.g., EPA 650.2)??  

Set ODM2.Methods.MethodName:  
- Sample File --> default to 'Collection'?? 
- Chemistry File --> 'Method_Name'   

Set ODM2.Methods.MethodDescription:  
- NULL  

ODM2.Methods.MethodLink:  
- NULL 

ODM2.Methods.OrganizationID:
- NULL, or  
- Organizations.OrganizationID 
- Sample File --> Organization responsible for the sample collection, i.e. Hatfield
- Chemistry File --> the lab performing the analysis (i.e. Maxxam)  

## Organizations

ODM2Core.Organizations.OrganizationID:  
- Identity column

ODM2Core.Organizations.OrganizationTypeCV:  
- 'Company', or 'Analytical laboratory' depending on whether related to a site visit or sample collection action

ODM2Core.Organizations.OrganizationCode:  
- First 3 letters of Org Name  

ODM2Core.Organization.OrganizationName:  
- Chemistry File --> Lab_Name  
- Sample File --> Get from CoC

ODM2Core.Organization.OrganizationDescription:  
- NULL

ODM2Core.Organization.OrganizationLink:  
- NULL

ODM2Core.Organization.ParentOrganizationID:  
- NULL


## People

ODM2Core.People.PersonID:  
- Identity Column

ODM2Core.People.PersonFirstName:  
- Obtain from CoC, or default to ‘’ ??

ODM2Core.People.PersonMiddleName:
- NULL

ODM2Core.People.PersonLastName: 
- Obtain from CoC, or default to ‘’ ?? 

## Affiliations  

ODM2Core.Affiliations.AffiliationID:  
- Identity column

ODM2Core.Affiliations.PersonID:  
- People.PersonID

ODM2Core.Affiliations.OrganizationID:  
- Organization.OrganizationID (might vary depending on Sample or Chemistry file context)

ODM2Core.Affiliations.IsPrimaryOrganizationContact:   
- NULL

ODM2Core.Affiliations.AffiliationStartDate:   
- Obtain from CoC, or if unavailable DateTime.Now??

ODM2Core.Affiliations.AffiliationEndDate:   
- NULL

ODM2Core.Affiliations.PrimaryPhone:  
- NULL  
 
ODM2Core.Affiliations.PrimaryEmail:  
- Obtain from CoC, or default to ‘’

ODM2Core.Affiliations.PrimaryAddress:  
- NULL

ODM2Core.Affiliations.PersonLink:  
- NULL  

## Actions

ODM2.Actions.ActionID:  
- Identity column  

ODM2.Actions.ActionTypeCV:  
- Sample File --> 'Instrument Deployment', 'Sample collection' 
- Chemistry File --> 'Specimen Analysis'

ODM2.Actions.BeginDateTime:  
- Sample File --> Sampled_Date_Time (applies to Chemistry File as well)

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
- true??

ODM2.ActionBy.RoleDescription:  
- NULL

## Feature Actions

ODM2Core.FeatureActions.FeatureActionID:  
- Identity column  

ODM2Core.FeatureActions.SamplingFeatureID:  
- SamplingFeatures.SamplingFeatureUUID  

ODM2Core.FeatureActions.ActionID:  
- Actions.ActionID  

## Results 

ODM2Core.Results.ResultID: 
- Identity column

ODM2Core.Results.ResultUUID: 
- Chemistry File --> SampleCode

ODM2Core.Results.FeatureActionID:  
- FeatureActions.FeatureActionID

ODM2Core.Results.ResultTypeCV: 
- 'measurement' ?? 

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
- Sample File --> Matrix_Type 
- Chemistry File --> obtain from COC, or default to 'liquidAqueous' ??

ODM2Core.Results.ValueCount: 
- 1 ??

## Result Extension Properties

ODM2ExtensionProperties.ResultExtensionPropertyValues.BridgeID:   
- ??

ODM2ExtensionProperties.ResultExtensionPropertyValues.ResultID:  
- Result.ResultUUID

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyID:  
- Property.PropertyID

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyValue:  
- Sample File --> Lab_Sample_ID , Lab_Report_Number  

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

ODM2ExtensionProperties.ResultExtensionPropertyValues.BridgeID:   
- ??

ODM2ExtensionProperties.ResultExtensionPropertyValues.SamplingFeatureID:  
- SamplingFeature.SamplingFeatureUUID

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyID:  
- Property.PropertyID

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyValue:  
- Sample File --> Sample_Type

## Result Annotations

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

Annotations.Annotations.AnnotationID:  
- Identity column

Annotations.Annotations.AnnotationTypeCV:    
- ??

Annotations.Annotations.AnnotationCode:  
- NULL

Annotations.Annotations.AnnotationText:  
- Sample File --> Lab_Comments 
- Chemistry File --> Comments

Annotations.Annotations.AnnotationDateTime:  
- NULL

Annotations.Annotations.AnnotationUTCOffset:  
- NULL

Annotations.Annotations.AnnotatorID:  
- NULL
  
Annotations.Annotations.CitationID:  
- NULL
 
## Units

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

ODM2Core.ProcessingLevels.ProcessingLevelID:  
- Identity column
    
ODM2Core.ProcessingLevels.ProcessingLevelCode:  
- ??
    
ODM2Core.ProcessingLevels.Definition:  
- NULL
   
ODM2Core.ProcessingLevels.Explanation:  
- NULL
    

## Variables

ODM2Core.Variables.VariableID:
- Chemistry File --> ChemCode   

ODM2Core.Variables.VariableTypeCV:  
- Chemical??
   
ODM2Core.Variables.VariableCode:  
- Take first 2 letters of variable name??
     
ODM2Core.Variables.VaribleNameCV:  
- Chemistry File --> OriginalChemName
     
ODM2Core.Variables.VariableDefinition:  
- NULL 
    
ODM2Core.Variables.SpeciationCV:  
- NULL 
     
ODM2Core.Variables.NoDataValue:  
- ??
     


## RelatedFeatures:

ODM2SamplingFeatures.RelatedFeatures.RelationID
- Identity column

ODM2SamplingFeatures.RelatedFeatures.SamplingFeatureID:  
- SamplingFeature.SamplingFeatureUUID
 
ODM2SamplingFeatures.FeatureParents.RelationshipTypeCV: 
- Sample File --> 'IsParentOf'   
- Chemistry File --> 'IsChildOf'  
 
ODM2SamplingFeatures.FeatureParents.RelatedFeatureID: 
- Parent_Sample (sample file)

ODM2SamplingFeatures.FeatureParents.SpatialOffsetID: 
- NULL 
    

## Related Actions

The "Sample collection" Activities are related to the "Sample analysis" Actions and I want to store that relationship. So, I need to relate them in the ODM2Core.RelatedActions table.

Note: @MaxActionID and @SampleCount have to be calculated before either of the "Sample collection" or "Sample analysis" Actions are created in the database.

ODM2Core.RelatedActions.RelationID:  
- ''

ODM2Core.RelatedActions.ActionID:  
- Action.ActionID
    
ODM2Core.RelatedActions.RelationshipTypeCV:  
- ??
    
ODM2Core.RelatedActions.RelatedActionID:  
- Action.ActionID (of the related action)
    

## MeasurementResults for Sample-based Results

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
- 'average'/'bestEasySystematicEstimator'/'categorical'/'constantOverInterval'/'continuous'/'cumulative'/'incremental'/'maximum'/'median'/'minimum'/'mode'/'sporadic'/'standardDeviation'/'unknown'/'variance'
  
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
    

## Annotations for ResultValues


ODM2Annotations.Annotations.AnnotationID:  
- Identity Column
    
ODM2Annotations.Annotations.AnnotationTypeCV:  
- 'resultAnnotation'/'measurementResultValueAnnotation'
    
ODM2Annotations.Annotations.AnnotationCode:  
- NULL
    
ODM2Annotations.Annotations.AnnotationText:  
- default to '' ??
   
ODM2Annotations.Annotations.AnnotationDateTime:  
- NULL
 
ODM2Annotations.Annotations.AnnotationUTCOffset:  
- NULL

ODM2Annotations.Annotations.AnnotatorID:  
- NULL


## Adding records to the ODM2Annotations.MeasurementResultValueAnnotations table:

ODM2Annotations.MeasurementResultValueAnnotations.BridgeID:  
- NULL

ODM2Annotations.MeasurementResultValueAnnotations.ValueID:  
- MeasurementResultValues.ValueID
   
ODM2Annotations.MeasurementResultValueAnnotations.AnnotationID:  
- Annotation.AnnotationID
     


## Data Quality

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

ODM2.DataSets.DataSetID:
- Identity column

ODM2.DataSets.DataSetUUID:
-  SDG ??

ODM2.DataSets.DataSetTypeCV:
- 'multiTimeSeries'/'multiVariableSpecimenMeasurements'/'other'/'singleTimeSeries'/'specimenTimeSeries' ??

ODM2.DataSets.DataSetCode:
- default to '' ??  

ODM2.DataSets.DataSetTitle:
- Obtain from CoC, or default to '' ??

ODM2.DataSets.DataSetAbstract:
- default to '' ?? 

## DataSet Results

ODM2.DataSetsResults.BridgeID  
- NULL

ODM2.DataSetsResults.DataSetID  
- DataSet.DataSetID

ODM2.DataSetsResults.ResultID  
- Result.ResultID