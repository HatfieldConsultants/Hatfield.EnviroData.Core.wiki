QAQC information provides an estimate of the total uncertainty and degree of contamination associated with the data. Total uncertainty is the variability (precision plus bias) associated with the sample collection and sample analyses. An allowable upper limit on total uncertainty (i.e., data quality objectives) should be established for each program and this value should not be exceeded. The limit will reflect the required level of confidence in the data and is arrived at with the assistance of a statistician (an example of the required level of confidence might be - 95% confidence that the data are within 30% of the true conditions). In those instances where the level is exceeded, all associated sample values (or outliers) must be flagged in both the database and in the final report. The decision whether to use data that fail to meet the prescribed data quality objectives is a matter of discretion, but all data must be included in the report. The authors must identify and provide the rationale for the exclusion of any data from interpretation.

References:
* [AGAT labs](http://www.agatlabs.com/cms/files/projects/1/documents/UnderstandingQuality.pdf)
* [AESRD](http://esrd.alberta.ca/water/programs-and-services/surface-water-quality-program/documents/QualityAssuranceSurfaceWater-Jul2006.pdf)
* [BC MELP](https://www.for.gov.bc.ca/hts/risc/pubs/aquatic/interp/index.htm)

Table:  General guidelines for types of quality control samples and their frequency

| Sample Type | AESRD Recommended Frequency | What the data shows | Comments |
| ------------- |:-------------:| ------------- |:-------------:| 
| Field Blanks | 1/10 | Contamination from bottles, collection methods, atmosphere, preservatives. | Treat as real sample. |
| Trip Blank | 1 per trip | Contamination from bottles, caps, preservatives | Not opened in field. |
| Equipment Blank | 1/Every fifth site | Carry-over between sites | Do when carry-over possible. |
| Filtration Blank | As needed | Contamination from filters or filtration equipment | When contamination is suspected. |
| Spikes | 1/20 | Bias | Only for variables of concern |
| Replicates or Splits | 1/10 | Lab and field precision | Usually only for variables known to be above detection limit |
| Reference | Once at beginning of season or new project | Accuracy Performance test before sampling begins |
 

##Field Blank
Field blanks are exposed to the sampling environment at the site and handled as a “real” sample. They provide information on contamination from all phases of sampling and analysis. They should be done routinely and at a reasonably high frequency. Field blanks should be prepared during or immediately after collecting environmental samples at the sampling site. Other types of blanks are used to pinpoint problem areas.


##Trip Blank
Trip blanks are bottles filled with blank water at the lab and transported to and from the field without being opened. For certain analyses, preservatives might be added at the lab before being sent to the field staff. They are used to check for contamination from the bottles, caps or preservatives. They are especially useful for volatile compounds, but can be used for any type of variable. Trip blanks can become contaminated when stored for long periods, and therefore should be used within one week  

##Equipment blanks
Samples of de-ionized water that is used to rinse sampling equipment. This type of blank is useful in documenting the effectiveness of the cleaning or decontamination of equipment.

##Filtration blanks (or rinsate blanks)
De-ionized water that is passed through the filtration apparatus in the same manner as the sample. Analysis of the filtrate provides an indication of the types of contaminants that may have been introduced through contact with the filtration apparatus. Filtration blanks are also used as a check for potential cross-contamination through inadequate field filtration/cleaning techniques.

#EnviroData handling of QAQC data
The data file that contains WQ QAQC data should be separated from regular sampling data, and should have a modified format. The format of the QAQC data worksheet for both ASL and WQ data should:
* Add a new “QAQC Sample Type” column, with allowable values being “Trip Blank”, “Field Blank” and “Duplicate”. The type of QAQC sample should not be encoded elsewhere and plain-english should be used;
* For duplicate samples (replicates), the sampling site ID is required, and must match exactly the siteID where the duplicate was taken at;
* For field blanks, the sampling site ID is required, and must match exactly the siteID where the field-blank was taken at; 
* For trip, equipment and filtration blanks (or any QAQC sample that is taken only once-per-sampling trip), the sampling site ID should be left blank; and
* All result values that are at-or-below the method detection limit should be set to the MDL value.

All other fields in the WQ QAQC data are expected to conform to the same standard as regular WQ sampling data.

When selecting which WQ QAQC data to display in-line with the regular sampling data, we will:
* Include site-specific QAQC data (ie duplicates and field blanks) only if the user has chosen that station; and
* Include non site-specific QAQC data (ie trip, equipment and filtration blanks)  if the sampling date is in the time-period requested by user (the user can choose any station sampled during the chosen period and the non site-specific QAQC data will be displayed).

#Other information from AGAT labs (that should probably be ignored)
![](https://cloud.githubusercontent.com/assets/6529732/8937495/b29968c2-350d-11e5-9bdd-41944dd330e1.JPG)