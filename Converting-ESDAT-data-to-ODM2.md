This document covers the transformation of [ESDAT ELDF](http://www.esdat.net/Lab_Specifications.aspx) data to the [ODM2](https://github.com/UCHIC/ODM2) schema. 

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

## Sample File:

#### Adding records to ODM2Core.SamplingFeatures:

Set ODM2Core.SamplingFeatures.SamplingFeatureUUID = Field_ID  
Set ODM2Core.SamplingFeatures.SamplingFeatureTypeCV = 'Site'  
Set ODM2Core.SamplingFeatures.SamplingFeatureCode = '???'  
Set ODM2Core.SamplingFeatures.SamplingFeatureName = NULL  
Set ODM2Core.SamplingFeatures.SamplingFeatureDescription = NULL  
Set ODM2Core.SamplingFeatures.SamplingFeatureGeoTypeCV = NULL  
Set ODM2Core.SamplingFeatures.FeatureGeometry = NULL  
Set ODM2Core.SamplingFeatures.Elevation_m = Depth  
Set ODM2Core.SamplingFeautres.ElevationDatumCV = null  


#### Sites

Set ODM2SamplingFeatures.Sites.SamplingFeautureID =   
Set ODM2SamplingFeatures.Sites.SiteTypeCV =   
Set ODM2SamplingFeatures.Sites.Latitude =   
Set ODM2SamplingFeatures.Sites.Longitude =   
Set ODM2SamplingFeatures.Sites.LatLongDatumID =   


#### Methods

Set ODM2.Methods.MethodID = identity
Set ODM2.Methods.MethodTypeCV = 'Observation'
Set ODM2.Methods.MethodCode = ''
Set ODM2.Methods.MethodName = ''
Set ODM2.Methods.MethodDescription = NULL
Set ODM2.Methods.MethodLink = 
Set ODM2.Methods.OrganizationID =  


#### Organizations

Set ODM2Core.Organizations.OrganizationID = Identity
Set ODM2Core.Organizations.OrganizationTypeCV = 'Company'
Set ODM2Core.Organizations.OrganizationCode = First 3 letters of Org Name
Set ODM2Core.Organization.OrganizationName = Lab_Name
Set ODM2Core.Organization.OrganizationDescription = 'A company providing field crew'
Set ODM2Core.Organization.OrganizationLink = 'www.hatfieldgroup.ca' or other
Set ODM2Core.Organization.ParentOrganizationID = NULL


#### People

Set ODM2Core.People.PersonFirstName = 
Set ODM2Core.People.PersonLastName = 

#### Affiliations

Set ODM2Core.Affiliations.PersonID = 
Set ODM2Core.Affiliations.OrganizationID = 
Set ODM2Core.Affiliations.IsPrimaryOrganizationContact = 
Set ODM2Core.Affiliations.AffiliationStartDate = 
Set ODM2Core.Affiliations.AffiliationEndDate = 
Set ODM2Core.Affiliations.PrimaryPhone = 
Set ODM2Core.Affiliations.PrimaryEmail = 
Set ODM2Core.Affiliations.PrimaryAddress = 
Set ODM2Core.Affiliations.PersonLink = 


Set ODM2.Actions.ActionID = identity
Set ODM2.Actions.ActionTypeCV = 'Instrument Deployment'
Set ODM2.Actions.BeginDateTime = ??
Set ODM2.Actions.EndDateTime = Sampled_Date_Time
Set ODM2.Actions.EndDateTimeUTCOffset = NULL
Set ODM2.Actions.ActionDescription = 'Sample collection'
Set ODM2.Actions.ActionFileLink = NULL

Set ODM2.ActionBy.ActionID = Actions.ActionID
Set ODM2.ActionBy.AffiliationID = People.PersonID
Set ODM2.ActionBy.IsActionLead = true/false
Set ODM2.ActionBy.RoleDescription = 'Field Technician'

#### Feature Actions

Set ODM2Core.FeatureActions.SamplingFeatureID = SamplingFeatures.SamplingFeatureUUID
Set ODM2Core.FeatureActions.ActionID = Actions.ActionID

#### Results 

Set ODM2Core.Results.ResultID = 
Set ODM2Core.Results.ResultUUID = SampleCode
Set ODM2Core.Results.FeatureActionID = 
Set ODM2Core.Results.ResultTypeCV = 
Set ODM2Core.Results.VariableID = 
Set ODM2Core.Results.UnitsID = 
Set ODM2Core.Results.TaxonomicClassifierID = 
Set ODM2Core.Results.ProcessingLevelID = 
Set ODM2Core.Results.ResultDateTime = 
Set ODM2Core.Results.ValidDateTime = NULL
Set ODM2Core.Results.ValidDateTimeUTCOffset = NULL
Set ODM2Core.Results.StatusCV = 
Set ODM2Core.Results.SampledMediumCV = Matrix_Type
Set ODM2Core.Results.ValueCount = 
Set ODM2Core.Results.IntendedObservationSpacing = 

#### Result Extensions

Set ODM2ExtensionProperties.ResultExtensionPropertyValues.BridgeID =   
Set ODM2ExtensionProperties.ResultExtensionPropertyValues.ResultID =  
Set ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyID =  
Set ODM2ExtensionProperties.ResultExtensionPropertyValues.PropertyValue =  Lab_Sample_ID , Lab_Report_Number, Sample_Type

#### Result Annotations

Set Annotations.ResultAnnotations.BridgeID =  
Set Annotations.ResultAnnotations.ResultID =  
Set Annotations.ResultAnnotations.AnnotationID =  
Set Annotations.ResultAnnotations.BeginDateTime =  
Set Annotations.ResultAnnotations.EndDateTime =  

Set Annotations.Annotations.AnnotationID =  
Set Annotations.Annotations.AnnotationTypeCV =  
Set Annotations.Annotations.AnnotationCode =  
Set Annotations.Annotations.AnnotationText = Lab_Comments  
Set Annotations.Annotations.AnnotationDateTime =  `
Set Annotations.Annotations.AnnotationUTCOffset =  
Set Annotations.Annotations.AnnotatorID =  
Set Annotations.Annotations.CitationID =  
 


## Chemistry File:

Set ODM2Core.Units.UnitsID =   
Set ODM2Core.Units.UnitsTypeCV =   Result_Unit
Set ODM2Core.Units.UnitsAbbreviation =   
Set ODM2Core.Units.UnitsName =   

Set ODM2Core.ProcessingLevels.ProcessingLevelID = 
Set ODM2Core.ProcessingLevels.ProcessingLevelCode = 
Set ODM2Core.ProcessingLevels.Definition = 
Set ODM2Core.ProcessingLevels.Explanation = 

#### Variables

Set ODM2Core.Variables.VariableID =   
Set ODM2Core.Variables.VariableTypeCV =   
Set ODM2Core.Variables.VariableCode =   
Set ODM2Core.Variables.VaribleNameCV =   
Set ODM2Core.Variables.VariableDefinition =  
Set ODM2Core.Variables.SpeciationCV =   
Set ODM2Core.Variables.NoDataValue =   

#### SamplingFeatures and Specimens

Set ODM2Core.SamplingFeatures.SamplingFeatureID = 
Set ODM2Core.SamplingFeatures.SamplingFeatureTypeCV = 'Specimen'
Set ODM2Core.SamplingFeatures.SamplingFeatureCode = 
Set ODM2Core.SamplingFeatures.SamplingFeatureName = 
Set ODM2Core.SamplingFeatures.SamplingFeatureDescription = 'Water Quality Sample' 
Set ODM2Core.SamplingFeatures.SamplingFeatureGeoTypeCV = NULL - not applicable for Specimens
Set ODM2Core.SamplingFeatures.FeatureGeometry = NULL - not applicable for Specimens
Set ODM2Core.SamplingFeatures.Elevation_m = NULL - not applicable for Specimens
Set ODM2Core.SamplingFeatures.ElevationDatumCV = NULL - not applicable for Specimens
Specimens in ODM2SamplingFeatures.Specimens: 

Set ODM2SamplingFeatures.Specimens.SamplingFeatureID = 
Set ODM2SamplingFeatures.Specimens.SpecimenTypeCV = 
Set ODM2SamplingFeatures.Specimens.SpecimenMediumCV = 
Set ODM2SamplingFeatures.Specimens.IsFieldSpecimen =  

#### Specimens in ODM2SamplingFeatures.RelatedFeatures:

Set ODM2SamplingFeatures.RelatedFeatures.SamplingFeatureID = 
Set ODM2SamplingFeatures.FeatureParents.RelationshipTypeCV = 
Set ODM2SamplingFeatures.FeatureParents.RelatedFeatureID = 
Set ODM2SamplingFeatures.FeatureParents.SpatialOffsetID = NULL - don't need this for any of my samples
Sample Collection Actions

Since I have a bunch of water quality samples (Specimens) in my ODM1 database, I need to create a "Sample collection" Action for each sample. Make sure to filter out DataValues that do not have a sample (e.g., include only DataValues where ODM1.DataValues.SampleID IS NOT NULL).

Set ODM2Core.Actions.ActionID = 
Set ODM2Core.Actions.ActionTypeCV = 'Sample collection'
Set ODM2Core.Actions.MethodID = 
Set ODM2Core.Actions.BeginDateTime = 
Set ODM2Core.Actions.BeginDateTimeUTCOffset = 
Set ODM2Core.Actions.EndDateTime = 
Set ODM2Core.Actions.EndDateTimeUTCOffset = 
Set ODM2Core.Actions.ActionDescription = 'Sample collection'
Set ODM2Core.Actions.ActionFileLink = 

Populate ODM2Core.ActionBy for "Sample collection" Actions: Each "Sample collection" action is performed by a person. In ODM1, I only have the person that is affiliated with the Source record. So, I arbitrarily use that person as the "Sample collector".

Set ODM2Core.ActionBy.ActionID = 
Set ODM2Core.ActionBy.AffiliationID = 
Set ODM2Core.ActionBy.IsActionLead = 1
Set ODM2Core.ActionBy.RoleDescription = 'Sample collector'

Populate ODM2Core.FeatureActions for "Sample collection" Actions: Now I need to add records to the FeatureActions table linking the "Sample collection" Actions to the Specimen SamplingFeatures that were collected.

Set ODM2Core.FeatureActions.SamplingFeatureID = 
Set ODM2Core.FeatureActions.ActionID = 

#### Sample Analysis Actions

The "Sample analysis" Actions on the Specimens I just created for my water quality samples are the Actions that create the Measurement Results. So, I need to create a "Sample analysis" Action for each Specimen to link it to its Result. I don't have any information about the dates and times at which the "Sample analysis" Actions occurred and so I am just going to use the dates and times recorded with the DataValues in the ODM1 database.

Set ODM2Core.Actions.ActionID = 
Set ODM2Core.Actions.ActionTypeCV = 'Sample analysis'
Set ODM2Core.Actions.MethodID = ODM2.Methods.MethodID - this is the MethodID for the appropriate LabMethod from ODM1, which I have already added to the database
Set ODM2Core.Actions.BeginDateTime =
Set ODM2Core.Actions.BeginDateTimeUTCOffset = 
Set ODM2Core.Actions.EndDateTime = 
Set ODM2Core.Actions.EndDateTimeUTCOffset = 
Set ODM2Core.Actions.ActionDescription = 'Sample laboratory analysis'
Set ODM2Core.Actions.ActionFileLink = NULL

Populate ODM2Core.ActionBy for "Sample analysis" Actions: Each "Sample analysis" action is performed by a person. In ODM1, I only have the person that is affiliated with the Source record. So, I arbitrarily use that person as the "Analyst".

Set ODM2Core.ActionBy.ActionID = 
Set ODM2Core.ActionBy.AffiliationID = 
Set ODM2Core.ActionBy.IsActionLead = 1
Set ODM2Core.ActionBy.RoleDescription = 'Analyst'
Populate ODM2Core.FeatureActions for "Sample analysis" Actions: Now I need to add records to the FeatureActions table linking the "Sample analysis" Actions to the Specimen SamplingFeatures that they were performed on. Here I used a table variable to get back the records inserted into FeatureActions, so then I can easily join them to the temporary specimen information table to create the Results in the next step.

Set ODM2Core.FeatureActions.SamplingFeatureID = 
Set ODM2Core.FeatureActions.ActionID = 

#### Results

For my sample based data, each Result record will detail a "Measurement" Result that has a single ResultValue. First I had to insert a record for the Measurement ResultType in the ResultTypesCV table. I used the temporary specimen info table I created and the table variable I created to get the inserted records back from the FeatureActions table to generate all of the Results information.

Set ODM2Core.Results.ResultID = 
Set ODM2Core.Results.FeatureActionID = 
Set ODM2Core.Results.ResultTypeCV = 'Measurement'
Set ODM2Core.Results.VariableID = 
Set ODM2Core.Results.UnitsID = 
Set ODM2Core.Results.TaxonomicClassifierID = NULL
Set ODM2Core.Results.ProcessingLevelID = 1
Set ODM2Core.Results.ResultDateTime = 
Set ODM2Core.Results.ResultDateTimeUTCOffset = 
Set ODM2Core.Results.ValidDateTime = NULL
Set ODM2Core.Results.ValidDateTimeUTCOffset = NULL
Set ODM2Core.Results.StatusCV = 'Complete'
Set ODM2Core.Results.SampledMediumCV = 
Set ODM2Core.Results.ValueCount = 1

#### Related Actions

The "Sample collection" Activities are related to the "Sample analysis" Actions and I want to store that relationship. So, I need to relate them in the ODM2Core.RelatedActions table.

Note: @MaxActionID and @SampleCount have to be calculated before either of the "Sample collection" or "Sample analysis" Actions are created in the database.

Set ODM2Core.RelatedActions.ActionID = 
Set ODM2Core.RelatedActions.RelationshipTypeCV = 
Set ODM2Core.RelatedActions.RelatedActionID = 

#### MeasurementResults for Sample-based Results

Add the records for each Measurement Result to the MeasurementResults table.

Set ODM2Results.MeasurementResults.ResultID = 
Set ODM2Results.MeasurementResults.XLocation = NULL
Set ODM2Results.MeasurementResults.XLocationUnitsID = NULL
Set ODM2Results.MeasurementResults.YLocation = NULL
Set ODM2Results.MeasurementResults.YLocationUnitsID = NULL
Set ODM2Results.MeasurementResults.ZLocation = 
Set ODM2Results.MeasurementResults.ZLocationUnitsID = 
Set ODM2Results.MeasurementResults.SpatialReferenceID = 
Set ODM2Results.MeasurementResults.CensorCodeCV =
Set ODM2Results.MeasurementResults.QualityCodeCV = NULL
Set ODM2Results.MeasurementResults.AggregationStatisticCV = 
Set ODM2Results.MeasurementResults.TimeAggregationInterval = 
Set ODM2Results.MeasurementResults.TimeAggregationIntervalUnitsID = 

#### MeasurementResultValues for Sample-based Results

Add the DataValues from the Sample-based data in ODM1 to ODM2 as ResultValues.

Set ODM2Results.MeasurementResultValues.ValueID = 
Set ODM2Results.MeasurementResultValues.ResultID = 
Set ODM2Results.ResultValues.DataValue = 
Set ODM2Results.ResultValues.ValueDateTime =
Set ODM2Results.ResultValues.ValueDateTimeUTCOffset = 

#### Annotations for ResultValues

#### Adding records to the ODM2Annotations.Annotations table:

Set ODM2Annotations.Annotations.AnnotationID = 
Set ODM2Annotations.Annotations.AnnotationTypeCV = 
Set ODM2Annotations.Annotations.AnnotationCode = 
Set ODM2Annotations.Annotations.AnnotationText =
Set ODM2Annotations.Annotations.AnnotationDateTime = NULL 
Set ODM2Annotations.Annotations.AnnotationUTCOffset = NULL
Set ODM2Annotations.Annotations.AnnotatorID = NULL

#### Adding records to the ODM2Annotations.MeasurementResultValueAnnotations table:

Set ODM2Annotations.MeasurementResultValueAnnotations.ValueID = 
Set ODM2Annotations.MeasurementResultValueAnnotations.AnnotationID =  


#### Methods

Set ODM2.Methods.MethodID = identity
Set ODM2.Methods.MethodTypeCV = 'SpecimenAnalysis'
Set ODM2.Methods.MethodCode = ''
Set ODM2.Methods.MethodName = Method_Name  
Set ODM2.Methods.MethodDescription = '' OR NULL  
Set ODM2.Methods.MethodLink = NULL  
Set ODM2.Methods.OrganizationID = Organizations.OrganizationID -- should match the lab performing the analysis  