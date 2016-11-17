## SCON Send
**`scon_status_t scon_send`**`(`  
                                 `scon_handle_t scon_handle,`  
                                 `scon_proc_t *peer,`   
                                 `scon_buffer_t *buf,`  
                                 `scot_msg_tag_t tag`,  
                                 `scon_send_cbfunc_t cbfunc`,  
                                 `void *cbdata,`  
                                 `scon_info_t info[],`  
                                 `size_t ninfo)`                 
### Description
Send a message asynchronously  to the specified peer on the SCON with the specified tag  
### Arguments
* @param scon_handle - The handle (reference) to the SCON.    
* @param peer - pointer to the destination process to which the message must be sent   
* @param buf - pointer to the message to be sent (refer to scon.h for scon_buffer_t definition).  
* @param tag - A user specified tag to match the sends and recvs (tags 1-100 are reserved for system defined messages).   
* @param cbfunc - pointer to the send callback function. The callback function is called once the message was sent on the wire by the sender at which point the caller is free to release the message buffer. Library returns the send status, the destination process, the msg buffer, the tag and the cbdata from the original send request (refer to scon.h for scon_send_cbfunc_t definition).    
* @param cbdata - opaque pointer to users data to be returned with the callback.  
* @param info[] - optional array of info keys specifying the behavior of the send operation. The info[] array is expected to be NULL for normal sends, in which case the overall SCON level behavior (properties and configuration) is applied to the send operation. However the caller may populate the array to request special treatment of a send message. Note that the current implementation does not support send specific info keys. In the future the library may support send specific info keys like:  
  1. key SCON_SEND_NUM_RETRIES = "scon.send.num.retries" - describes the number of times the sender must retry the message in the event of a failure. The value is an uint32 which is greater than 0.  
  2. key SCON_SEND_REQUEST_ACK = "scon.send.request.ack"- describes recv side ACK behavior, value is a bool. When this key is set the library requests the dest process to ack the message and completes the send request upon receiving the ACK.  
  3. key SCON_SEND_MSG_PRIORITY = "scon.send.msg.priority" - describes the priority class of the message, value is an enum that corresponds to the priority classes supported by the underlying fabric.  
* @param ninfo - size of the info array (number of info keys)   

### Return Value
Returns success if the request was successfully parsed and queued for sending on the wire.
### Detailed Flow  
This is an asynchronous call. The SCON library parses the request parameters, creates an internal send request object, queues the request for further processing and returns. When the internal send processing event fires the library routes the message to the destination along the SCON topology on the requested transport.
### Errors  
Input error - invalid SCON or the msg buffer was corrupted etc. The destination process has died or the msg cannot be routed to the destination because of intermediate node failure. 