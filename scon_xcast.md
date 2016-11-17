## SCON Xcast
**`scon_status_t scon_xcast`**`(`  
                                 `scon_handle_t scon_handle,`  
                                 `scon_proc_t *procs[],`  
                                 `size_t nprocs,`   
                                 `scon_buffer_t *buf,`  
                                 `scot_msg_tag_t tag`,  
                                 `scon_xcast_cbfunc_t cbfunc`,  
                                 `void *cbdata,`  
                                 `scon_info_t info[],`  
                                 `size_t ninfo)`                 
### Description
Xcast a message asynchronously to all(broadcast) or a subset(multicast) of SCON members.
### Arguments
* @param scon_handle - The handle (reference) to the SCON.  
* @param procs - array of member processes to which the xcast must be sent to. Default value is NULL, in which case the message is sent to all SCON members.  
* @param nprocs - number of elements in the procs array.
* @param buf - pointer to the message to be sent (refer to scon.h for scon_buffer_t definition).  
* @param tag - A user specified tag to match sends and recvs (tags 1-100 are reserved for system defined messages). 
* @param cbfunc - pointer to the xcast callback function. Requesting a callback on xcast completion is optional and it is only recommended when the caller needs to ensure reliable xcast. The callback function is called once the message is sent to all the participating processes and an ACK was received from all the edge processes of the xcast tree or mesh.. The library returns the xcast status, the participant procs[], the msg buffer, the tag and the cbdata from the original xcast request (refer to scon.h for scon_xcast_cbfunc_t definition)  
* @param cbdata - opaque pointer to users data to be returned with the callback.  
* @param info[] - optional array of info keys specifying the behavior of the operation. The default behavior is to send the xcast request along the SCON topology routing around failures if needed. The caller can override the default behavior by specifying the corresponding info keys. Current implementation of the library does not support xcast specific info keys. Here are a few info keys specific to xcast behavior that we are considering for future implementation.
  1. key SCON_XCAST_NOTIFY_ERROR = "scon.xcast.notify.error" - The caller can request the SCON library to notify the caller via a previously registered error handler, when an error occurs while sending an xcast on the tree. This is to accommodate for use cases which don't need notification of a successful xcast (cbfunc is NULL) but may need to handle the errors occurring on the SCON while relaying the xcast.
  2. key SCON_XCAST_RELIABLE = "scon.xcast.reliable" - By setting this key the caller instructs the SCON library to enable all the hooks for reliably broadcasting the message to all participants. When this key is set the library shall try to route around failures to broadcast the message.

### Return Value
Returns success if the request was successfully parsed and queued for sending on the wire.
### Detailed Flow  
This is an asynchronous call. The SCON library parses the request parameters, creates an internal request object, queues the request for further processing and returns. When the internal event fires, the xcast requested is routed along the SCON topology. In addition to relaying the message along the SCON topology tree, the library also requests for ACKs from the edge processes upon receiving the xcast relay message. If xcast completion notification is requested by the caller, then the library tracks the expected ACKs and completes the request once all ACKs are received.
### Errors  
Input error - invalid SCON or the msg buffer was corrupted etc. 
Route failures or node failures - the message could not be sent to all xcast participants.