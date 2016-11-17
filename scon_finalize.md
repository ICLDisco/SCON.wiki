## SCON Finalize
**`scon_status_t scon_finalize`**`()`  
                           
### Description
Finalize the SCON library
### Arguments
None  
### Return Value
Returns status following release of resources.  

### Algorithm/Flow  
Before calling finalize the application is expected to delete all active SCONs, failing to do so could result in ungraceful shutdown of the SCON operations. The library ensures that there are no active SCONs and closes all the active frameworks and plugins and releases all the global variables, that were allocated and initialized during init. If a SCON is active at the time of finalize then its operations are shutdown before releasing resources.  

### Errors  
Finalize can fail in the rear case where there are active SCONs, that could not be shutdown.