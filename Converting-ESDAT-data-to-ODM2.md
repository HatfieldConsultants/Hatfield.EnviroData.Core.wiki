**This document covers the transformation of [ESDAT ELDF](http://www.esdat.net/Lab_Specifications.aspx) data to the [ODM2](https://github.com/UCHIC/ODM2) schema.** 

The ESDAT format includes a sample file and a chemistry file. The sample file refers to the sample collected by a field crew on a site; the chemistry file refers to the various specimen in the sample analysed by a laboratory.

Required ODM2 Schemas

The following ODM2 schemas are required for the transformation:

ODM2Core
ODM2DataQuality
ODM2ExtensionProperties
ODM2SamplingFeatures
ODM2Results
ODM2Annotations
ODM2CV 


## SamplingFeatures:

ODM2Core.SamplingFeatures.SamplingFeatureUUID:  
- When referring to the sample file, this maps to Field_ID; for a chemistry file, this references the Sample file's Results.UUID    

ODM2Core.SamplingFeatures.SamplingFeatureTypeCV:  
- 'Site' for a sample file, 'Specimen' for a chemistry file    

ODM2Core.SamplingFeatures.SamplingFeatureCode: 
- '???'      

ODM2Core.SamplingFeatures.SamplingFeatureName: 
- NULL, or Site name, or Specimen name    

ODM2Core.SamplingFeatures.SamplingFeatureDescription:  
- NULL, 'Lake', 'Water Quality Sample', etc...  
    
ODM2Core.SamplingFeatures.SamplingFeatureGeoTypeCV:  
- NULL     

ODM2Core.SamplingFeatures.FeatureGeometry:  
- NULL      

ODM2Core.SamplingFeatures.Elevation_m:  
- Depth (from sample file)     

ODM2Core.SamplingFeautres.ElevationDatumCV:  
- NULL      

## Specimen

ODM2SamplingFeatures.Specimens.SamplingFeatureID:
- ''
 
ODM2SamplingFeatures.Specimens.SpecimenTypeCV:
- ''
 
ODM2SamplingFeatures.Specimens.SpecimenMediumCV:
- ''
  
ODM2SamplingFeatures.Specimens.IsFieldSpecimen:
- ''
   

## Sites

Set ODM2SamplingFeatures.Sites.SamplingFeautureID:
- ''
    
Set ODM2SamplingFeatures.Sites.SiteTypeCV:
- ''
    
Set ODM2SamplingFeatures.Sites.Latitude:
- ''
    
Set ODM2SamplingFeatures.Sites.Longitude:
- ''
    
Set ODM2SamplingFeatures.Sites.LatLongDatumID:
- ''
    

## Methods

ODM2.Methods.MethodID:  
- identity  

ODM2.Methods.MethodTypeCV:  
- 'Observation' (or is it 'Instrument Deployment') when making a site visit (sample file), 'SpecimenAnalysis' when the lab analyses a sample (chemistry file)  

ODM2.Methods.MethodCode:  
- ''

Set ODM2.Methods.MethodName:  
- Could be NULL during a sampling action, and match to 'Method_Name' in the chemistry file during analysis  

Set ODM2.Methods.MethodDescription:  
- NULL  

ODM2.Methods.MethodLink:  
- NULL 

ODM2.Methods.OrganizationID:
- Organizations.OrganizationID (First the Organization responsible for the sample collection, i.e. Hatfield, and then the lab performing the analysis i.e. Maxxam)  

## Organizations

ODM2Core.Organizations.OrganizationID:  
- Identity

ODM2Core.Organizations.OrganizationTypeCV:  
-'Company', or 'Analytical laboratory' depending on whether related to a site visit or sample collection action

ODM2Core.Organizations.OrganizationCode:  
- First 3 letters of Org Name  

ODM2Core.Organization.OrganizationName:  
- Lab_Name, for the chemistry file  

ODM2Core.Organization.OrganizationDescription:  
- 'A company providing field crew'

ODM2Core.Organization.OrganizationLink:  
- 'www.hatfieldgroup.ca' or other

ODM2Core.Organization.ParentOrganizationID:  
- NULL


## People

ODM2Core.People.PersonFirstName:  
- identity

ODM2Core.People.PersonFirstName:
- sampler or analyzer's first name 

ODM2Core.People.PersonLastName: 
- sampler or analyzer's last name 

## Affiliations  

ODM2Core.Affiliations.PersonID:  
- People.PersonID

ODM2Core.Affiliations.OrganizationID:  
- Organization.OrganizationID

ODM2Core.Affiliations.IsPrimaryOrganizationContact:   
- NULL

ODM2Core.Affiliations.AffiliationStartDate:   
- Now

ODM2Core.Affiliations.AffiliationEndDate:   
- NULL

ODM2Core.Affiliations.PrimaryPhone:  
- NULL  
 
ODM2Core.Affiliations.PrimaryEmail:  
-  ''  

ODM2Core.Affiliations.PrimaryAddress:  
- ''

ODM2Core.Affiliations.PersonLink:  
- NULL  

## Actions

ODM2.Actions.ActionID:  
- identity

ODM2.Actions.ActionTypeCV:  
- 'Instrument Deployment', 'Sample collection', 'Specimen Analysis'

ODM2.Actions.BeginDateTime:  
- ??

ODM2.Actions.EndDateTime:  
- Sampled_Date_Time

ODM2.Actions.EndDateTimeUTCOffset:  
- NULL

ODM2.Actions.ActionDescription:   
- 'Sample collection', 'Specimen Analysis' or whatever it is

ODM2.Actions.ActionFileLink:    
- NULL  

## Action By

ODM2.ActionBy.ActionID:  
- Actions.ActionID

ODM2.ActionBy.AffiliationID:  
- People.PersonID

ODM2.ActionBy.IsActionLead:  
- true/false

ODM2.ActionBy.RoleDescription:  
- 'Field Technician'

## Feature Actions

ODM2Core.FeatureActions.SamplingFeatureID:  
- SamplingFeatures.SamplingFeatureUUID

ODM2Core.FeatureActions.ActionID:  
- Actions.ActionID

## Results 

ODM2Core.Results.ResultID: 
- identity

ODM2Core.Results.ResultUUID: 
- SampleCode

ODM2Core.Results.FeatureActionID:  
- FeatureActions.FeatureActionID

ODM2Core.Results.ResultTypeCV: 
- 'Measurement', '???'

ODM2Core.Results.VariableID:
- Variable.VariableID

ODM2Core.Results.UnitsID:
- Units.UnitID, Result_Unit from chemistry file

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
- 'Complete'

ODM2Core.Results.SampledMediumCV:  
- Matrix_Type for sample file, for chem file obtain from COC?


ODM2Core.Results.ValueCount: 
- 1

ODM2Core.Results.IntendedObservationSpacing: 
- ''


## Result Extensions

ODM2ExtensionProperties.ResultExtensionPropertyValues.BridgeID:   
- ''

ODM2ExtensionProperties.ResultExtensionPropertyValues.ResultID:  
- ''

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyID:  
- ''

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyValue:  
- Lab_Sample_ID , Lab_Report_Number (sample file)

## Sampling Feature Extensions

ODM2ExtensionProperties.ResultExtensionPropertyValues.BridgeID:   
- ''

ODM2ExtensionProperties.ResultExtensionPropertyValues.ResultID:  
- ''

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyID:  
- ''

ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyValue:  
- Sample_Type (Sample file)

## Result Annotations

Annotations.ResultAnnotations.BridgeID:  


Annotations.ResultAnnotations.ResultID:  
- ''

Annotations.ResultAnnotations.AnnotationID:  
- ''

Annotations.ResultAnnotations.BeginDateTime:  
- ''

Annotations.ResultAnnotations.EndDateTime:  
- ''

Annotations.Annotations.AnnotationID:  
- ''

Annotations.Annotations.AnnotationTypeCV:    
- ''

Annotations.Annotations.AnnotationCode:  
- ''

Annotations.Annotations.AnnotationText:  
- Lab_Comments (sample file), Comments (chemistry file)  

Annotations.Annotations.AnnotationDateTime:  
- ''

Annotations.Annotations.AnnotationUTCOffset:  
- ''

Annotations.Annotations.AnnotatorID:  
- ''
  
Annotations.Annotations.CitationID:  
- ''
 
## Units

ODM2Core.Units.UnitsID:  
- ''

ODM2Core.Units.UnitsTypeCV :  
- Result_Unit

ODM2Core.Units.UnitsAbbreviation:   
- ''

ODM2Core.Units.UnitsName:   
- '' 

## Processing Levels

ODM2Core.ProcessingLevels.ProcessingLevelID:  
- ''
    
ODM2Core.ProcessingLevels.ProcessingLevelCode:  
- ''
    
ODM2Core.ProcessingLevels.Definition:  
- ''
   
ODM2Core.ProcessingLevels.Explanation:  
- ''
    

## Variables

ODM2Core.Variables.VariableID:
- ChemCode (chemistry file)  

ODM2Core.Variables.VariableTypeCV:  
- ''
   
ODM2Core.Variables.VariableCode:  
- ''
     
ODM2Core.Variables.VaribleNameCV:  
- OriginalChemName
     
ODM2Core.Variables.VariableDefinition:  
- '' 
    
ODM2Core.Variables.SpeciationCV:  
- '' 
     
ODM2Core.Variables.NoDataValue:  
- ''
     


## RelatedFeatures:

ODM2SamplingFeatures.RelatedFeatures.SamplingFeatureID:  
- ''
 
ODM2SamplingFeatures.FeatureParents.RelationshipTypeCV: 
- '' 

ODM2SamplingFeatures.FeatureParents.RelatedFeatureID: 
- Parent_Sample (sample file)

ODM2SamplingFeatures.FeatureParents.SpatialOffsetID: 
- NULL 

## Sample Collection Actions

Populate ODM2Core.ActionBy for "Sample collection" Actions: Each "Sample collection" action is performed by a person. In ODM1, I only have the person that is affiliated with the Source record. So, I arbitrarily use that person as the "Sample collector".

Set ODM2Core.ActionBy.ActionID:  
- ''
    
Set ODM2Core.ActionBy.AffiliationID:  
- ''
    
Set ODM2Core.ActionBy.IsActionLead:  
- 1

Set ODM2Core.ActionBy.RoleDescription:  
- 'Sample collector'

Populate ODM2Core.FeatureActions for "Sample collection" Actions: Now I need to add records to the FeatureActions table linking the "Sample collection" Actions to the Specimen SamplingFeatures that were collected.

ODM2Core.FeatureActions.SamplingFeatureID:  
- '' 
    
ODM2Core.FeatureActions.ActionID:  
- ''
    
## Sample Analysis Actions

The "Sample analysis" Actions on the Specimens I just created for my water quality samples are the Actions that create the Measurement Results. So, I need to create a "Sample analysis" Action for each Specimen to link it to its Result. I don't have any information about the dates and times at which the "Sample analysis" Actions occurred and so I am just going to use the dates and times recorded with the DataValues in the ODM1 database.

ODM2Core.Actions.ActionID:  
- 
    
ODM2Core.Actions.ActionTypeCV:  
- 'Sample analysis'
ODM2Core.Actions.MethodID:  
- ODM2.Methods.MethodID 

ODM2Core.Actions.BeginDateTime:  
- ''
   
ODM2Core.Actions.BeginDateTimeUTCOffset:  
- ''
    
ODM2Core.Actions.EndDateTime:  
- ''
    
ODM2Core.Actions.EndDateTimeUTCOffset:  
- '' 
    
ODM2Core.Actions.ActionDescription:  
- 'Sample laboratory analysis'

ODM2Core.Actions.ActionFileLink:  
- NULL

## Action By

ODM2Core.ActionBy.ActionID:  
- ''
    
ODM2Core.ActionBy.AffiliationID:  
- ''
    
ODM2Core.ActionBy.IsActionLead:  
- 1

ODM2Core.ActionBy.RoleDescription:  
- 'Analyst'

## Feature Actions

ODM2Core.FeatureActions.SamplingFeatureID:  
- ''
    
ODM2Core.FeatureActions.ActionID:  
- ''
    

## Related Actions

The "Sample collection" Activities are related to the "Sample analysis" Actions and I want to store that relationship. So, I need to relate them in the ODM2Core.RelatedActions table.

Note: @MaxActionID and @SampleCount have to be calculated before either of the "Sample collection" or "Sample analysis" Actions are created in the database.

ODM2Core.RelatedActions.ActionID:  
- ''
    
ODM2Core.RelatedActions.RelationshipTypeCV:  
- ''
    
ODM2Core.RelatedActions.RelatedActionID:  
- ''
    

## MeasurementResults for Sample-based Results

Add the records for each Measurement Result to the MeasurementResults table.

ODM2Results.MeasurementResults.ResultID:  
- ''
    
ODM2Results.MeasurementResults.XLocation:  
- NULL

ODM2Results.MeasurementResults.XLocationUnitsID :  
- NULL

ODM2Results.MeasurementResults.YLocation:  
- NULL

ODM2Results.MeasurementResults.YLocationUnitsID:  
- NULL

ODM2Results.MeasurementResults.ZLocation:  
- '' 

ODM2Results.MeasurementResults.ZLocationUnitsID:  
- ''
    
ODM2Results.MeasurementResults.SpatialReferenceID:  
- ''
    
ODM2Results.MeasurementResults.CensorCodeCV:  
- ''
   
ODM2Results.MeasurementResults.QualityCodeCV:  
- NULL

ODM2Results.MeasurementResults.AggregationStatisticCV:  
- ''
  
ODM2Results.MeasurementResults.TimeAggregationInterval:  
- ''
    
ODM2Results.MeasurementResults.TimeAggregationIntervalUnitsID:  
- ''
    

## MeasurementResultValues for Sample-based Results


ODM2Results.MeasurementResultValues.ValueID:  
- ''
    
ODM2Results.MeasurementResultValues.ResultID:  
- '' 
    
ODM2Results.ResultValues.DataValue:  
- ''
    
ODM2Results.ResultValues.ValueDateTime:  
- Analysed_Date  

ODM2Results.ResultValues.ValueDateTimeUTCOffset:  
- ''
    

## Annotations for ResultValues

## Adding records to the ODM2Annotations.Annotations table:

ODM2Annotations.Annotations.AnnotationID:  
- ''
    
ODM2Annotations.Annotations.AnnotationTypeCV:  
- ''
    
ODM2Annotations.Annotations.AnnotationCode:  
- ''
    
ODM2Annotations.Annotations.AnnotationText:  
- ''
   
ODM2Annotations.Annotations.AnnotationDateTime:  
- NULL
 
ODM2Annotations.Annotations.AnnotationUTCOffset:  
- NULL

ODM2Annotations.Annotations.AnnotatorID:  
- NULL


## Adding records to the ODM2Annotations.MeasurementResultValueAnnotations table:

ODM2Annotations.MeasurementResultValueAnnotations.ValueID:  
- ''
   
ODM2Annotations.MeasurementResultValueAnnotations.AnnotationID:  
- ''
     


## Data Quality

ODM2.DataQuality.DataQualityID:  
- identity
   
ODM2.DataQuality.DataQualityTypeCV:  
- 'MethodDetectionLimit', 'LowerConfidenceLimit', etc.

ODM2.DataQuality.DataQualityCode:  
- 'ECL', 'LCL', etc   

ODM2.DataQuality.DataQualityValue:  
- UCL, LCL, EQL 

ODM2.DataQuality.DataQualityValueUnitsID:  
- EQL_Units 

ODM2.DataQuality.DataQualityDescription:  
- ''
   
ODM2.DataQuality.DataQualityLink:  
- NULL  

## DataSets

ODM2.DataSets.DataSetID:
- 

ODM2.DataSets.DataSetUUID:
-  SDG ()

ODM2.DataSets.DataSetTypeCV:
- ''

ODM2.DataSets.DataSetCode:
- ''  

ODM2.DataSets.DataSetTitle:
- ''  

ODM2.DataSets.DataSetAbstract:
- '' 
