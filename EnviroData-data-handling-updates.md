EnviroData must handle data in appropriate ways : 
* Revisit how QAQC samples can be assigned to a set of sites (potentially assign a blank to a set of sites);
* Handling non-detects better
  * We will always be recording the value reported by the lab (the MRV - the minimally-reported value), and not just storing the MDL when the result is at or below the MDL;
  * Trying to store more information about the detection limits – including the method detection limit (MDL), the limit of detection (LOD), the limit of quantification (LOQ) and the reporting limit (RL)
  * Ensuring that non-detects are reported on properly
