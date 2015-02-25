This document covers the transformation of [ESDAT ELDF](http://www.esdat.net/Lab_Specifications.aspx) data to the [ODM2](https://github.com/UCHIC/ODM2) schema. 

The ESDAT format includes a sample file and a chemistry file. The sample file refers to the sample as a whole, whereas the chemistry file includes the various analytes.

Required ODM2 Schemas

The following ODM2 schemas are required for the transformation:

ODM2Core
ODM2DataQuality
ODM2ExtensionProperties
ODM2SamplingFeatures
ODM2Results
ODM2Annotations
ODM2CV (or it will when we implement it)

### Sample File:

Adding records to ODM2Core.SamplingFeatures:

Set ODM2Core.SamplingFeatures.SamplingFeatureUUID = Field_ID
Set ODM2Core.SamplingFeatures.SamplingFeatureTypeCV = 'Site'
Set ODM2Core.SamplingFeatures.SamplingFeatureCode = 
Set ODM2Core.SamplingFeatures.SamplingFeatureName = 
Set ODM2Core.SamplingFeatures.SamplingFeatureDescription = 
Set ODM2Core.SamplingFeatures.SamplingFeatureGeoTypeCV = 
Set ODM2Core.SamplingFeatures.FeatureGeometry = null
Set ODM2Core.SamplingFeatures.Elevation_m = Depth
Set ODM2Core.SamplingFeautres.ElevationDatumCV = null


Set ODM2SamplingFeatures.Sites.SamplingFeautureID = 
Set ODM2SamplingFeatures.Sites.SiteTypeCV = 
Set ODM2SamplingFeatures.Sites.Latitude = 
Set ODM2SamplingFeatures.Sites.Longitude = 
Set ODM2SamplingFeatures.Sites.LatLongDatumID = 


Set ODM2Core.Units.UnitsID = 
Set ODM2Core.Units.UnitsTypeCV = e
Set ODM2Core.Units.UnitsAbbreviation = 
Set ODM2Core.Units.UnitsName = 


Set ODM2Core.ProcessingLevels.ProcessingLevelID = 
Set ODM2Core.ProcessingLevels.ProcessingLevelCode = 
Set ODM2Core.ProcessingLevels.Definition = 
Set ODM2Core.ProcessingLevels.Explanation = 

Variables

Set ODM2Core.Variables.VariableID = 
Set ODM2Core.Variables.VariableTypeCV = 
Set ODM2Core.Variables.VariableCode = 
Set ODM2Core.Variables.VaribleNameCV = 
Set ODM2Core.Variables.VariableDefinition = 
Set ODM2Core.Variables.SpeciationCV = 
Set ODM2Core.Variables.NoDataValue = 

Methods

Set ODM2Core.Methods.MethodID = 
Set ODM2.Methods.MethodTypeCV =
Set ODM2.Methods.MethodCode = 
Set ODM2.Methods.MethodName = 
Set ODM2.Methods.MethodDescription = 
Set ODM2.Methods.MethodLink =
Set ODM2.Methods.OrganizationID = 

Organizations

Set ODM2Core.Organizations.OrganizationID = 
Set ODM2Core.Organizations.OrganizationTypeCV = 
Set ODM2Core.Organizations.OrganizationCode = 
Set ODM2Core.Organization.OrganizationName = 
Set ODM2Core.Organization.OrganizationDescription = 
Set ODM2Core.Organization.OrganizationLink = 
Set ODM2Core.Organization.ParentOrganizationID = 
Set ODM2.Organizations.OrganizationTypeCV = 'Analytical Laboratory'
Set ODM2.Organizations.OrganizationCode = 
Set ODM2.Organizations.OrganizationName = 
Set ODM2.Organizations.OrganizationDescription = 
Set ODM2.Organizations.OrganizationLink = NULL 
Set ODM2.Organizations.ParentOrganizationID = 

Set ODM2.Methods.MethodID = 
Set ODM2.Methods.MethodTypeCV = 
Set ODM2.Methods.MethodCode =
Set ODM2.Methods.MethodName =
Set ODM2.Methods.MethodDescription = 
Set ODM2.Methods.MethodLink = 
Set ODM2.Methods.OrganizationID = 

People

Set ODM2Core.People.PersonFirstName = 
Set ODM2Core.People.PersonLastName = 

Affiliations

Set ODM2Core.Affiliations.PersonID = 
Set ODM2Core.Affiliations.OrganizationID = 
Set ODM2Core.Affiliations.IsPrimaryOrganizationContact = 
Set ODM2Core.Affiliations.AffiliationStartDate = 
Set ODM2Core.Affiliations.AffiliationEndDate = 
Set ODM2Core.Affiliations.PrimaryPhone = 
Set ODM2Core.Affiliations.PrimaryEmail = 
Set ODM2Core.Affiliations.PrimaryAddress = 
Set ODM2Core.Affiliations.PersonLink = 



Set ODM2.Actions.ActionID = O
Set ODM2.Actions.ActionTypeCV =
Set ODM2.Actions.BeginDateTime = 
Set ODM2.Actions.EndDateTime = 
Set ODM2.Actions.ActionDescription = 
Set ODM2.Actions.ActionFileLink = 
Set ODM2.ActionBy.ActionID = 
Set ODM2.ActionBy.AffiliationID = 
Set ODM2.ActionBy.IsActionLead = 
Set ODM2.ActionBy.RoleDescription = 

Set ODM2Core.FeatureActions.SamplingFeatureID = 
Set ODM2Core.FeatureActions.ActionID = 

Results for Sensor-Based Data

Set ODM2Core.Results.ResultID = 
Set ODM2Core.Results.ResultUUID =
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
Set ODM2Core.Results.SampledMediumCV = 
Set ODM2Core.Results.ValueCount = 
Set ODM2Core.Results.IntendedObservationSpacing = 


SamplingFeatures and Specimens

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

Specimens in ODM2SamplingFeatures.RelatedFeatures:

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

Sample Analysis Actions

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

Results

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

Related Actions

The "Sample collection" Activities are related to the "Sample analysis" Actions and I want to store that relationship. So, I need to relate them in the ODM2Core.RelatedActions table.

Note: @MaxActionID and @SampleCount have to be calculated before either of the "Sample collection" or "Sample analysis" Actions are created in the database.

Set ODM2Core.RelatedActions.ActionID = ODM1.Samples.SampleID + @MaxActionID - the "Sample collection" Action
Set ODM2Core.RelatedActions.RelationshipTypeCV = 'isSampleCollectionFor' - this is supposed to be a CV, but I just made it up for now. The term I used asserts that the Action recorded by ActionID (the "Sample collection" Action) *isSampleCollectionFor** the Action recorded in RelatedActionID (the "Sample analysis" Action).
Set ODM2Core.RelatedActions.RelatedActionID = ODM1.Samples.SampleID + @MaxActionID + @SampleCount - the "Sample analysis" Action
MeasurementResults for Sample-based Results

Add the records for each Measurement Result to the MeasurementResults table.

Set ODM2Results.MeasurementResults.ResultID = @MaxResultID + ODM1.DataValues.ValueID
Set ODM2Results.MeasurementResults.XLocation = NULL
Set ODM2Results.MeasurementResults.XLocationUnitsID = NULL
Set ODM2Results.MeasurementResults.YLocation = NULL
Set ODM2Results.MeasurementResults.YLocationUnitsID = NULL
Set ODM2Results.MeasurementResults.ZLocation = ODM1.DataValues.OffsetValue
Set ODM2Results.MeasurementResults.ZLocationUnitsID = ODM1.OffsetTypes.OffsetUnitsID
Set ODM2Results.MeasurementResults.SpatialReferenceID = ODM2SamplingFeatures.SpatialReferences.SpatialReferenceID - Here I have to get the SpatialReferenceID for the ODM1 OffsetTypes that I added to ODM2 as SpatialReferences
Set ODM2Results.MeasurementResults.CensorCodeCV = ODM1.DataValues.CensorCode
Set ODM2Results.MeasurementResults.QualityCodeCV = NULL
Set ODM2Results.MeasurementResults.AggregationStatisticCV = ODM1.Variables.DataType
Set ODM2Results.MeasurementResults.TimeAggregationInterval = ODM1.SeriesCatalog.TimeSupport
Set ODM2Results.MeasurementResults.TimeAggregationIntervalUnitsID = ODM1.SeriesCatalog.TimeUnitsName
NOTE: I handled the ODM1 Offset the same as for TimeSeries Results. See the notes above about potential problems.

MeasurementResultValues for Sample-based Results

Add the DataValues from the Sample-based data in ODM1 to ODM2 as ResultValues.

Set ODM2Results.MeasurementResultValues.ValueID = ODM1.DataValues.ValueID
Set ODM2Results.MeasurementResultValues.ResultID = @MaxResultID + ODM1.DataValues.ValueID
Set ODM2Results.ResultValues.DataValue = ODM1.DataValues.DataValue
Set ODM2Results.ResultValues.ValueDateTime = ODM1.DataValues.LocalDateTime
Set ODM2Results.ResultValues.ValueDateTimeUTCOffset = ODM1.DataValues.UTCOffset
Annotations for ResultValues

I need to add the DataValue Qualifiers from ODM1 to ODM2. DataValue Qualifiers were the only types of Annotations supported by ODM1.

Adding records to the ODM2Annotations.Annotations table:

Set ODM2Annotations.Annotations.AnnotationID = ODM1.Qualifiers.QualifierID - I can do this because DataValue Qualifiers are the only Annotations in ODM1
Set ODM2Annotations.Annotations.AnnotationTypeCV = 'Data Value Qualifier' - this needs to eventually conform to a CV
Set ODM2Annotations.Annotations.AnnotationCode = ODM1.Qualifiers.QualifierCode
Set ODM2Annotations.Annotations.AnnotationText = ODM1.Qualifiers.QualifierDescription - had to truncate this to 500 characters to match ODM2 schema. ODM1 allowed more characters.
Set ODM2Annotations.Annotations.AnnotationDateTime = NULL - I really don't know anything about when these annotations were applied
Set ODM2Annotations.Annotations.AnnotationUTCOffset = NULL
Set ODM2Annotations.Annotations.AnnotatorID = NULL
Adding records to the ODM2Annotations.TimeSeriesResultValueAnnotations table:

Set ODM2Annotations.TimeSeriesResultValueAnnotations.ValueID = ODM1.DataValues.ValueID - I can do this because I preserved the ValueIDs when I moved the data across
Set ODM2Annotations.TimeSeriesResultValueAnnotations.AnnotationID = ODM1.DataValues.QualifierID - I can do this because I used the QualifierIDs from ODM1 as the AnnotationIDs in ODM2
Adding records to the ODM2Annotations.MeasurementResultValueAnnotations table:

Set ODM2Annotations.MeasurementResultValueAnnotations.ValueID = ODM1.DataValues.ValueID - I can do this because I preserved the ValueIDs when I moved the data across
Set ODM2Annotations.MeasurementResultValueAnnotations.AnnotationID = ODM1.DataValues.QualifierID - I can do this because I used the QualifierIDs from ODM1 as the AnnotationIDs in ODM2
(0 Records added to ODM2Annotations.MeasurementResultValueAnnotations)

TODO:

Modify some fields that should conform to CVs to use accepted CV values.
Status 