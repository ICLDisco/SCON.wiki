## SCON Barrier
**`scon_status_t scon_barrier`**`(`  
                                 `scon_handle_t scon_handle,`  
                                 `scon_proc_t *procs[],`  
                                 `size_t nprocs,`                                   
                                 `scon_barrier_cbfunc_t cbfunc`,  
                                 `void *cbdata,`  
                                 `scon_info_t info[],`  
                                 `size_t ninfo)`                 
### Description
Non blocking barrier (synchronization) function among all or requested participants of the SCON
### Arguments
* @param scon_handle - The handle (reference) to the SCON.  
* @param procs - array of member processes participating in the barrier. Default value is NULL, in which case the barrier is applied to all SCON members.  
* @param nprocs - number of elements in the procs array.
* @param cbfunc - pointer to the barrier release callback function. (refer to scon.h for scon_barrier_cbfunc_t)
* @param cbdata - opaque pointer to users data to be returned with the callback.  
* @param info[] - optional array of info keys specifying the behavior of the barrier operation. Timeout and blocking options for the barrier could be specified as info keys for the barrier. 
  1. key SCON_BARRIER_TIMEOUT = "scon.barrier.timeout" - specifies timeout for a barrier operation in seconds, it is recommended that all barrier participants specify the same timeout value if enabled. When the operation times out at a local process, the SCON library cancels the barrier operation, broadcasts a barrier release with a timeout error message to all participants.
  2. key SCON_BARRIER_BLOCKING = "scon.barrier.blocking" - the application can set this info key to request a blocking barrier operation, in which case the callback function should be set to NULL.
  3. key SCON_BARRIER_ALGORITHM = "scon.barrier.algorithm" - the barrier algorithm to be used for this operation. The value is a enum scon_barrier_algo_t that enumerates the various barrier algorithms supported by the library.   

* @param ninfo - num of info keys in info[]

### Return Value  
Returns success if the request was successfully parsed and queued for sending on the wire. 
 
### Detailed Flow  
The barrier operation is executed as a zero byte all gather operation. The default or the user selected algorithm is used to perform (track) the barrier operation, when the operation completes, the head process releases itself and the rest of the processes by broadcasting the barrier release msg to all participants.  

### Errors  
Input error - invalid SCON or participants.  
Participant or route failure  
A barrier operation is already in progress. Current implementation supports only one active operation among a given set of participants. 