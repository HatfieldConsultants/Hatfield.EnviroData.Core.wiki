The following is a list of variables, grouped by entity that are required and can not be set to null:

Action
* IsActionLead
* ActionTypeCV
* BeginDateTime

Affiliation
* AffiliationStartDate
* PrimaryEmail

Dataset
* DatasetTypeCV
* DatasetUUID
* DatasetCode
* DatasetTitle
* DatasetAbstract

ExtensionProperty
* PropertyName
* PropertyDataTypeCV

MeasurementResult
* CensorCodeCV
* QualityCodeCV
* AggregationStatisticCV

MeasurementResultValue
* DataValue
* ValueDateTime

Method
* MethodTypeCV
* MethodCode
* MethodName

Organization
* OrganizationTypeCV
* OrganizationCode
* OrganizationName

Person
* PersonFirstName
* PersonMiddleName
* PersonLastName

ProcessingLevel
* ProcessingLevelCode

RelatedAction
* ActionID
* RelationshipTypeCV
* RelatedActionID
* Action
* Action1

ResultExtensionPropertyValue
* PropertyID
* PropertyValue

Result
* ResultTypeCV
* ResultDateTime
* SampledMediumCV
* ValueCount

SamplingFeature
* SamplingFeatureTypeCV
* SamplingFeatureCode
* SamplingFeatureUUID

Unit
* UnitsTypeCV
* UnitsAbbreviation
* UnitsName

Variable
* VariableTypeCV
* VariableCode
* VariableNameCV
* SpeciationCV
* NoDataValue

This list should be updated in sync with the Validate() function in each corresponding ODM2MapperBase that enforces these restrictions. Refer to the corresponding Validate() function for the most up-to-date restrictions.