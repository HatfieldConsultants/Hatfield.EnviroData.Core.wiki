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
Set ODM2.Methods.MethodCode = so I just set the MethodCode = ID
Set ODM2.Methods.MethodName = ODM1.LabMethods.LabMethodName
Set ODM2.Methods.MethodDescription = ODM1.LabMethods.LabMethodDescription
Set ODM2.Methods.MethodLink = ODM1.LabMethods.LabMethodLink
Set ODM2.Methods.OrganizationID = ODM2.Organizations.OrganizationID - used the OrganizationIDs for the Analytical Laboratory Organizations that I just created.
People

There is no separate People table in ODM1. However, there is a contact person for each organization in the ODM1.Sources table. So, I created a record in the ODM2.People table for each person in the ODM1.Sources table. I used a substring function that splits the person's name into first and last. This may not work for all names - especially in cases where someone has input a middle name or initial. The mapping may be imperfect for some ODM1 databases.

Set ODM2Core.People.PersonFirstName = CAST(SUBSTRING(ODM1.Sources.ContactName, 1, CHARINDEX(' ', ODM1.Sources.ContactName) - 1) AS VARCHAR(255))
Set ODM2Core.People.PersonLastName = CAST(SUBSTRING(ODM1.Sources.ContactName, CHARINDEX(' ', ODM1.Sources.ContactName) + 1, 8000) AS VARCHAR(255))
Affiliations

There is no Affiliations entity in ODM1. So, I just mapped the PersonIDs to the Organizations from which they came in the ODM1 database.

Set ODM2Core.Affiliations.PersonID = ODM2Core.People.PersonID
Set ODM2Core.Affiliations.OrganizationID = ODM1.Sources.SourceID
Set ODM2Core.Affiliations.IsPrimaryOrganizationContact = 1 - this is essentially what inclusion of this person in the the ODM1 Sources table meant.
Set ODM2Core.Affiliations.AffiliationStartDate = the current system date. This is required and ODM1 does not have this information. So, it is set to the current system date.
Set ODM2Core.Affiliations.AffiliationEndDate = NULL - ODM1 does not have thins information, but it's nullable
Set ODM2Core.Affiliations.PrimaryPhone = ODM1.Sources.Phone
Set ODM2Core.Affiliations.PrimaryEmail = ODM1.Sources.Email
Set ODM2Core.Affiliations.PrimaryAddress = ODM1.Sources.Address + ODM1.Sources.City + ODM1.Sources.State + ODM1.Sources.State + ODM1.Sources.Zipcode
Set ODM2Core.Affiliations.PersonLink - NULL - doesn't exist in ODM1 so set to NULL.
Actions for Sensor-Based Data

Since I am not dealing with any of my equipment or field visit data yet, I am just going to add an "Observation Action" for each of the sensor-based time series in my ODM1 database. This could be a little problematic in the future as I really want my "Deployment Actions" associated with the Results, but for now I'm not going to do this. Since there is a 1:1 correspondence between Actions and Results for my sensor-based data, I can use the SeriesIDs from the ODM1.SeriesCatalog table for both ActionIDs and ResultIDs in my ODM2 database. But, I first have to filter out any time series in the ODM1 SeriesCatalog table that are for sample based data (e.g., they have values with a SampleID that is not NULL).

Set ODM2.Actions.ActionID = ODM1.SeriesCatalog.SeriesID
Set ODM2.Actions.ActionTypeCV = 'Observation Action' - this may be problematic in the future.
Set ODM2.Actions.BeginDateTime = ODM1.SeriesCatalog.BeginDateTime
Calculated ODM2.Actions.BeginDateTimeUTCOffset from ODM1.SeriesCatalog.BeginDateTime and ODM1.SeriesCatalog.BeginDateTimeUTC
Set ODM2.Actions.EndDateTime = ODM1.SeriesCatalog.EndDateTime
Calculated ODM2.Actions.EndDateTimeUTCOffset from ODM1.SeriesCatalog.EndDateTime and ODM1.SeriesCatalog.EndDateTimeUTC
Set ODM2.Actions.ActionDescription = 'Sensor deployment and observation' - this attribute doesn't exist in ODM1
Set ODM2.Actions.ActionFileLink = NULL - this attribute doesn't exist in ODM1
ActionBy records for Sensor-Based Data

Since there really isn't any information in ODM1 about who performed any of the Actions, I will assume that the contact person from each of the ODM1 Sources is the Observer and the lead of the ODM2 Observation Act. This part only works correctly because the Sensor deployment and observation Actions are the only Actions I have added so far.

Set ODM2.ActionBy.ActionID = ODM2.Actions.ActionID = ODM1.SeriesCatalog.SeriesID
Set ODM2.ActionBy.AffiliationID = ODM2.Affiliations.AffiliationID = ODM1.Sources.SourceID
Set ODM2.ActionBy.IsActionLead = 1
Set ODM2.ActionBy.RoleDescription = 'Observer'
FeatureActions for Sensor-Based Data

Since I used the ODM1 SiteID as the SamplingFeatureID in ODM2 and the ODM1 SeriesID for ActionID in ODM2, I can create this table by just querying the SiteID and SeriesID from the ODM1 SeriesCatalog table. But, I have to select DISTINCT time series that do not have DataValues associated with samples (e.g., only sensor-based data)

Set ODM2Core.FeatureActions.SamplingFeatureID = ODM1.SeriesCatalog.SiteID
Set ODM2Core.FeatureActions.ActionID = ODM1.SeriesCatalog.SeriesID
ResultTypeCV for Sensor-Based Data

Before I can create records in the ODM2 Results table I have to create a record in the ResultTypeCV table for the appropriate ResultType. Eventually, this table should be pre-populated, but for now, I just created the Time Series Coverage ResultType in the script.

Results for Sensor-Based Data

Similar to Actions, I can just use the SeriesIDs from the ODM1 SeriesCatalog table to identify the Results for sensor-based data from the ODM1 database. But, I first have to set the default value of the ResultUUID field in the ODM2Core.Results table to be a NEWSEQUENTIALID().

Set ODM2Core.Results.ResultID = ODM1.SeriesCatalog.SeriesID
Set ODM2Core.Results.ResultUUID = NEWSEQUENTIALID() - this is a SQL Server Function to generate a GUID, and I did this by setting the default value of the Attribute rather than creating a GUID on the fly (i.e., SQL Server generates the GUIS for me)
Set ODM2Core.Results.FeatureActionID = ODM2Core.FeatureActions.FeatureActionID - this is set for each combination of SiteID and SeriesID from the SeriesCatalog table in ODM1, so have to join on the SeriesCatalog
Set ODM2Core.Results.ResultTypeCV = 'Time Series Coverage'
Set ODM2Core.Results.VariableID = ODM1.SeriesCatalog.VariableID
Set ODM2Core.Results.UnitsID = ODM1.SeriesCatalog.VariableUnitsID
Set ODM2Core.Results.TaxonomicClassifierID = NULL - doesn't exist in ODM1 and don't need it for sensor-based data
Set ODM2Core.Results.ProcessingLevelID = ODM1.SeriesCatalog.QualityControlLevelID
Set ODM2Core.Results.ResultDateTime = current system date, e.g., the time the result was added to the database.
Calculated the ResultDateTimeUTCOffset from the current system date and the current system date as UTC
Set ODM2Core.Results.ValidDateTime = NULL
Set ODM2Core.Results.ValidDateTimeUTCOffset = NULL
Set ODM2Core.Results.StatusCV = 'Unknown' - ODM1 doesn't have any information about this, so I set to 'Unknown'.
Set ODM2Core.Results.SampledMediumCV = ODM1.SeriesCatalog.SampleMedium
Set ODM2Core.Results.ValueCount = ODM1.SeriesCatalog.ValueCount
Set ODM2Core.Results.IntendedObservationSpacing = 'Unknown' - this doesn't exist in ODM1 and since there is no info, just set to 'Unknown'
TimeSeriesResults for Sensor-Based Data

Given that I have used the ODM1.SeriesCatalog.SeriesID to identify the ODM2 Result for each sensor-based time series, I can use the SeriesIDs to create the records in the ODM2 TimeSeriesResult table. Since ODM1 only had a single OffsetValue, I need to create a new SpatialReference that represents the offset and then I will use just the ODM2 ZLocation to represent the ODM1 offset.

Set ODM2Results.TimeSeriesResults.ResultID = ODM1.SeriesCatalog.SeriesID
Set ODM2Results.TimeSeriesResults.XLocation = NULL - doesn't exist in ODM1
Set ODM2Results.TimeSeriesResults.XLocationUnitsID = Null - doesn't exist in ODM1
Set ODM2Results.TimeSeriesResults.YLocation = NULL - doesn't exist in ODM1
Set ODM2Results.TimeSeriesResults.YLocationUnitsID = NULL - doesn't exist in ODM1
Set ODM2Results.TimeSeriesResults.ZLocation = ODM1.DataValues.OffsetValue
Set ODM2Results.TimeSeriesResults.ZLocationUnitsID = ODM1.OffsetTypes.OffsetUnitsID
Set ODM2Results.TimeSeriesResults.SpatialReferenceID = ODM2SamplingFeatures.SpatialReferences.SpatialReferenceID - Here I have to get the SpatialReferenceID for the ODM1 OffsetTypes that I added to ODM2 as SpatialReferences
Set ODM2Results.TimeSeriesResults.IntendedTimeSpacing = NULL - doesn't exist in ODM1
Set ODM2Results.TimeSeriesResults.IntendedTimeSpacingUnitsID = NULL - doesn't exist in ODM1
Set ODM2Results.TimeSeriesResults.AggregationStatisticCV = ODM1.SeriesCatalog.DataType
NOTE: Not all ODM1 offsets are in the vertical direction and so mapping them all to the ZLocation may be incorrect for some Results. This will have to be corrected after the fact because there is no way to interpret the ODM1 Offset.

TimeSeriesResultValues for Sensor-Based Data

Given that I have used the ODM1.SeriesCatalog.SeriesID to identify the ODM2 Result for each sensor-based time series, I can use the SeriesIDs to identify the DataValues coming out of my ODM1 database. This operation has to filter out any DataValues that have a sample associated with them (I only want sensor-based data). But, while sufficient for my data, this simple filter may not be sufficient for all ODM1 databases. For now, I am assuming that DataValues only have Z offsets (see above). Again, while sufficient for my data, this simple filter may not be sufficient for all ODM1 databases that may have different types of offsets. Finally, I am preserving ValueIDs from the ODM1 database so I can go back later and add ODM2 Annotations for ODM1 Qualifiers.

Set ODM2Results.TimeSeriesResultValues.ValueID = ODM1.DataValues.ValueID
Set ODM2Results.TimeSeriesResultValues.ResultID = ODM1.SeriesCatalog.SeriesID
Set ODM2Results.TimeSeriesResultValues.DataValue = ODM1.DataValues.DataValue
Set ODM2Results.TimeSeriesResultValues.ValueDateTime = ODM1.DataValues.LocalDateTime
Set ODM2Results.TimeSeriesResultValues.ValueDateTimeUTCOffset = ODM1.DataValues.UTCOffset
Set ODM2Results.TimeSeriesResultValues.CensorCodeCV = ODM1.DataValues.CensorCode
Set ODM2Results.TimeSeriesResultValues.QualityCodeCV = Unknown - doesn't exist in ODM1 but is required
Set ODM2Results.TimeSeriesResultValues.TimeAggregationInterval = ODM1.SeriesCatalog.TimeSupport
Set ODM2Results.TimeSeriesResultValues.TimeAggregationIntervalUnitsID = ODM1.SeriesCatalog.TimeUnitsID
Implementation Notes for Sample-Based Data

SamplingFeatures and Specimens

ODM1 has a Samples table that is used to populate ODM2.Specimens. However, in ODM1, Samples were linked directly to DataValues. In ODM2, this is not the case. Linking water quality samples to DataValues in ODM2 requires going from Specimens --> SamplingFeatures --> FeatureActions --> Result --> MeasurementResults --> MeasurementResultValues.

I built a temporary table with a bunch of Specimen metadata so I could get the SamplingFeatureIDs, ActionIDs, FeatureActionIDs, and ResultIDs correct.
Set SamplingFeatureIDs for the Specimens by adding DISTINCT ODM1.Samples.SampleID to the maximum SamplingFeatureID already in the ODM2.SamplingFeatures table.
Set ActionIDs for "Sample collection" Actions by adding DISTINCT ODM1.Samples.SampleID to the maximum ActionID already in ODM2.
Assumed only one "Sample analysis" action per Sample. This is a little ambiguous in ODM1 because both SampleID and LabMethodID are in the Samples table. Given this, I set ActionIDs for "Sample analysis" Actions by adding DISTINCT ODM1.Samples.SampleID to the maximum SampleID from ODM1 and the maximum ActionID already in ODM2 (with @MaxActionID being calculated before adding the Sample Collection Actions)
It is possible to have multiple DataValues as the result of a laboratory analysis on a Sample in ODM1. This isn't the case for my dataset, but could happen for others. So, I created ResultIDs by adding the maximum ResultID already in the Results table to the ValueID for the sample-based DataValue from ODM1.
Specimens in ODM2Core.SamplingFeatures: My water quality samples in ODM1 are Specimen SamplingFeatures in ODM2. I first need to create records for the water quality samples in ODM2Core.SamplingFeatures.

Set ODM2Core.SamplingFeatures.SamplingFeatureID = ODM1.Samples.SampleID + @MaxSamplingFeatureID
Set ODM2Core.SamplingFeatures.SamplingFeatureTypeCV = 'Specimen'
Set ODM2Core.SamplingFeatures.SamplingFeatureCode = ODM1.Samples.LabSampleCode
Set ODM2Core.SamplingFeatures.SamplingFeatureName = NULL - this doesn't exist in ODM1, so set as NULL
Set ODM2Core.SamplingFeatures.SamplingFeatureDescription = 'Water Quality Sample' - This is appropriate for my database, but is not generic for all ODM1 databases. Might be better to just set this to something like "ODM1 Sample" or something generic like that
Set ODM2Core.SamplingFeatures.SamplingFeatureGeoTypeCV = NULL - not applicable for Specimens
Set ODM2Core.SamplingFeatures.FeatureGeometry = NULL - not applicable for Specimens
Set ODM2Core.SamplingFeatures.Elevation_m = NULL - not applicable for Specimens
Set ODM2Core.SamplingFeatures.ElevationDatumCV = NULL - not applicable for Specimens
Specimens in ODM2SamplingFeatures.Specimens: Next, I need to create records for each water quality sample in the ODM2SamplingFeautures.Specimens table.

Set ODM2SamplingFeatures.Specimens.SamplingFeatureID = ODM1.Samples.SampleID + @MaxSamplingFeatureID
Set ODM2SamplingFeatures.Specimens.SpecimenTypeCV = ODM1.Samples.SampleType
Set ODM2SamplingFeatures.Specimens.SpecimenMediumCV = ODM1.Variables.SampleMedium
Set ODM2SamplingFeatures.Specimens.IsFieldSpecimen = 1
Specimens in ODM2SamplingFeatures.RelatedFeatures: Once records have been created in both the Specimens and SamplingFeatures tables, I can add records to the ODM2SamplingFeatures.RelatedFeatures table to record which Site SamplingFeature each Specimen was collected at.

Set ODM2SamplingFeatures.RelatedFeatures.SamplingFeatureID = ODM1.Samples.SampleID + @MaxSamplingFeatureID
Set ODM2SamplingFeatures.FeatureParents.RelationshipTypeCV = 'wasCollectedAt' - this is supposed to be a CV, but I just made this up for now. But, this is essentially a way of saying that the Specimen recorded in SamplingFeatureID *wasCollectedAt** the SamplingFeature recorded in ParentFeatureID*.
Set ODM2SamplingFeatures.FeatureParents.RelatedFeatureID = ODM1.Sites.SiteID - I can do this because I used the SiteIDs from the ODM1 database as the SamplingFeatureIDs in the ODM2 database
Set ODM2SamplingFeatures.FeatureParents.SpatialOffsetID = NULL - don't need this for any of my samples
Sample Collection Actions

Since I have a bunch of water quality samples (Specimens) in my ODM1 database, I need to create a "Sample collection" Action for each sample. Make sure to filter out DataValues that do not have a sample (e.g., include only DataValues where ODM1.DataValues.SampleID IS NOT NULL).

Set ODM2Core.Actions.ActionID = @MaxActionID + ODM1.DataValues.SampleID
Set ODM2Core.Actions.ActionTypeCV = 'Sample collection'
Set ODM2Core.Actions.MethodID = ODM1.DataValues.MethodID - this only works for the LBR data because of the way I have specified the ODM1 Method for sample-based data values as a sample collection Method. But, this may not work for all ODM1 databases because other data managers may not have done this.
Set ODM2Core.Actions.BeginDateTime = ODM1.DataValues.LocalDateTime
Set ODM2Core.Actions.BeginDateTimeUTCOffset = ODM1.DataValues.UTCOffset
Set ODM2Core.Actions.EndDateTime = ODM1.DataValues.LocalDateTime
Set ODM2Core.Actions.EndDateTimeUTCOffset = ODM1.DataValues.UTCOffset
Set ODM2Core.Actions.ActionDescription = 'Sample collection'
Set ODM2Core.Actions.ActionFileLink = NULL
Populate ODM2Core.ActionBy for "Sample collection" Actions: Each "Sample collection" action is performed by a person. In ODM1, I only have the person that is affiliated with the Source record. So, I arbitrarily use that person as the "Sample collector".

Set ODM2Core.ActionBy.ActionID = @MaxActionID + ODM1.DataValues.SampleID
Set ODM2Core.ActionBy.AffiliationID = ODM1.Sources.SourceID - this works because I used the ODM1 SourceIDs as the OrganizationIDs in ODM2
Set ODM2Core.ActionBy.IsActionLead = 1
Set ODM2Core.ActionBy.RoleDescription = 'Sample collector'
Populate ODM2Core.FeatureActions for "Sample collection" Actions: Now I need to add records to the FeatureActions table linking the "Sample collection" Actions to the Specimen SamplingFeatures that were collected.

Set ODM2Core.FeatureActions.SamplingFeatureID = ODM1.Samples.SampleID + @MaxSamplingFeatureID
Set ODM2Core.FeatureActions.ActionID = @MaxActionID + ODM1.DataValues.SampleID
Sample Analysis Actions

The "Sample analysis" Actions on the Specimens I just created for my water quality samples are the Actions that create the Measurement Results. So, I need to create a "Sample analysis" Action for each Specimen to link it to its Result. I don't have any information about the dates and times at which the "Sample analysis" Actions occurred and so I am just going to use the dates and times recorded with the DataValues in the ODM1 database.

Set ODM2Core.Actions.ActionID = ODM1.Samples.SampleID + @MaxSampleID + @MaxActionID - the @MaxSampleID and @MaxActionID were evaluated before adding either the "Sample collection" or "Sample analysis" actions
Set ODM2Core.Actions.ActionTypeCV = 'Sample analysis'
Set ODM2Core.Actions.MethodID = ODM2.Methods.MethodID - this is the MethodID for the appropriate LabMethod from ODM1, which I have already added to the database
Set ODM2Core.Actions.BeginDateTime = ODM1.DataValues.LocalDateTime
Set ODM2Core.Actions.BeginDateTimeUTCOffset = ODM1.DataValues.UTCOffset
Set ODM2Core.Actions.EndDateTime = ODM1.DataValues.LocalDateTime
Set ODM2Core.Actions.EndDateTimeUTCOffset = ODM1.DataValues.UTCOffset
Set ODM2Core.Actions.ActionDescription = 'Sample laboratory analysis'
Set ODM2Core.Actions.ActionFileLink = NULL
Populate ODM2Core.ActionBy for "Sample analysis" Actions: Each "Sample analysis" action is performed by a person. In ODM1, I only have the person that is affiliated with the Source record. So, I arbitrarily use that person as the "Analyst".

Set ODM2Core.ActionBy.ActionID = ODM1.Samples.SampleID + @MaxActionID + @SampleCount - @MaxActionID and @SampleCount were evaluated before adding either the "Sample collection" or "Sample analysis" actions
Set ODM2Core.ActionBy.AffiliationID = ODM1.Sources.SourceID - this works because I used the ODM1 SourceIDs as the OrganizationIDs in ODM2
Set ODM2Core.ActionBy.IsActionLead = 1
Set ODM2Core.ActionBy.RoleDescription = 'Analyst'
Populate ODM2Core.FeatureActions for "Sample analysis" Actions: Now I need to add records to the FeatureActions table linking the "Sample analysis" Actions to the Specimen SamplingFeatures that they were performed on. Here I used a table variable to get back the records inserted into FeatureActions, so then I can easily join them to the temporary specimen information table to create the Results in the next step.

Set ODM2Core.FeatureActions.SamplingFeatureID = ODM1.Samples.SampleID + @MaxSamplingFeatureID
Set ODM2Core.FeatureActions.ActionID = ODM1.Samples.SampleID + @MaxActionID + @SampleCount - the "Sample analysis" Action
Results

For my sample based data, each Result record will detail a "Measurement" Result that has a single ResultValue. First I had to insert a record for the Measurement ResultType in the ResultTypesCV table. I used the temporary specimen info table I created and the table variable I created to get the inserted records back from the FeatureActions table to generate all of the Results information.

Set ODM2Core.Results.ResultID = @MaxResultID + ODM1.DataValues.ValueID
Set ODM2Core.Results.FeatureActionID = ODM2.ODM2Core.FeatureActions.FeatureActionID (these are the records I just inserted above)
Set ODM2Core.Results.ResultTypeCV = 'Measurement'
Set ODM2Core.Results.VariableID = ODM1.DataValues.VariableID - I can do this because I used the ODM1 VariableIDs in ODM2
Set ODM2Core.Results.UnitsID = ODM1.Variables.VariableUnitsID - I can do this because I used the ODM1 UnitsIDs in ODM2
Set ODM2Core.Results.TaxonomicClassifierID = NULL
Set ODM2Core.Results.ProcessingLevelID = 1
Set ODM2Core.Results.ResultDateTime = ODM1.DataValues.LocalDateTime
Set ODM2Core.Results.ResultDateTimeUTCOffset = ODM1.DataValues.UTCOffset
Set ODM2Core.Results.ValidDateTime = NULL
Set ODM2Core.Results.ValidDateTimeUTCOffset = NULL
Set ODM2Core.Results.StatusCV = 'Complete'
Set ODM2Core.Results.SampledMediumCV = ODM1.Variables.SampleMedium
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