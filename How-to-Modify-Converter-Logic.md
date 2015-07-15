We will be working with the ESDAT Converter in this tutorial. Note that similar steps can be followed to modify a different converter.

The converter takes several mappers (passed in as a factory) corresponding to an entity in the ODM2 database.

The ActionMapper is the core mapper that calls the other mappers. ActionMapper calls Map() for each mapper. Each mapper then calls the following methods in sequence to map the given data:

1. Scaffold. A new entity is created from scratch. This is the relevant method that we need to modify in order to change the mapping logic.
2. Get duplicate. The database is search for an identical entity. If found, a reference to this entity is returned. Note that this only applies to "duplicable" entities. For other entities (e.g. Results, MeasurementResults, etc.), new entries are always created.

![](https://cloud.githubusercontent.com/assets/4367787/8712043/5ff17ad4-2b0c-11e5-97a7-c52e153c6002.png)

To modify the mapping logic, find and change the Scaffold() method for each mapper as highlighted (yellow) in the sample mapper below.

![](https://cloud.githubusercontent.com/assets/4367787/8711936/40a69548-2b0b-11e5-90dc-a94a967408b1.PNG)