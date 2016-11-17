## SCON Deletion
**`scon_status_t scon_delete `**`(`  
                                 `scon_handle_t scon_handle,`  
                                 `scon_delete_cbfunc_t cbfunc`,  
                                 `void *cbdata`,  
                                 `scon_info_t info[],`    
                                 `size_t ninfo)`  
                           
### Description
Delete/teardown a SCON asynchronously. The SCON is quiesced and the teardown is coordinated among all members.   
### Arguments  
* @param scon_handle - reference to the SCON to teardown.  
* @param cbfunc - completion callback. The status of the delete operation, and the caller's callback data are returned to the caller.  
* @param cbdata - opaque pointer to users data to be returned with the callback.
* @param info[] - optional array of info keys specific to the delete operation, following is a sample list of keys specific to the delete operation.
  1. key SCON_DELETE_NOTIFY_ALL = "scon.del.notify.all" - This option is applicable for an unilateral teardown of the SCON i.e.  when a member wishes to exit the SCON because it encountered an error and is about to exit or it has completed all its SCON operations. When this key is set the library notifies the remaining members that the process is exiting from the SCON via broadcast. The local delete operation completes, once the process has relayed the xcast message corresponding to its exit. 
  2. key SCON_DELETE_SILENT = "scon.del.silent" - The caller can set this key to request the library to exit from the SCON silently without coordinating with or notifying others.  
  3. key SCON_DELETE_TIMEOUT = "scon.del.timeout" - This key specifies the timeout for a coordinated teardown of the SCON. By default the library coordinates the teardown operation by synchronizing all members on an internal delete barrier. The value of this key is an unsigned int representing the timeout in milliseconds for that barrier.
* @param ninfo - size of the info array (num info)  
  
### Return Value
Returns the status of the delete request.
### Algorithm/Flow  
The activity on the SCON is quiesced locally - deleting all posted recvs and completing all outstanding sends. Once the local quiescing is completed, the delete operation is coordinated among all the members by default. The operation completes when the delete barrier is released i.e. when all members have called delete. When the caller requests unilateral delete by specifying the appropriate info keys then the delete operation is considered complete, when the local delete steps complete.  
### Errors  
Input error - invalid SCON or unknown info keys.  
Timeout - The delete timeout fired before releasing the delete barrier.  
Route or node failures   