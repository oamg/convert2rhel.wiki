Convert2rhel exits codes and when they occur:
* 0
  * pre-conversion analysis (`convert2rhel analyze`) - the analysis has finished with no inhibitors
  * conversion (`convert2rhel convert`) - the system has been successfully converted to RHEL
* 1
  * an unexpected convert2rhel termination (traceback, rollback failure, etc.)
* 2
  * a conversion inhibitor is detected
    * unless the detected inhibitor is overriden by the user
    * applies to both the pre-conversion analysis (`convert2rhel analyze`) and conversion (`convert2rhel convert`)
