## SCON Receive
**`scon_status_t scon_recv`**`(`  
                                 `scon_handle_t scon_handle,`  
                                 `scon_proc_t *sender,`   
                                 `scot_msg_tag_t tag`,  
                                 `bool persistent `,    
                                 `scon_recv_cbfunc_t cbfunc`,  
                                 `void *cbdata,`  
                                 `scon_info_t info[],`  
                                 `size_t ninfo)`                 
### Description
Receive a message asynchronously with the specified tag from the specified peer on a SCON.  
### Arguments
* @param scon_handle - The handle (reference) to the SCON.  
* @param sender - pointer to the sending process from which the message must be received. The sender's rank can be a rank wild card to receive message from any sender
* @param tag - A user specified tag to match the recv and send (tags 1-100 are reserved for system defined messages).  
* @param persistent - boolean flag that specifies whether the posted recv is persistent or one time only
* @param cbfunc - pointer to the recv callback function. The callback function is called once a message with that tag is received on the SCON from the specified sender. Library returns the recv status, the sending process, the msg buffer, the tag and the cbdata from the original recv request (refer to scon.h for scon_recv_cbfunc_t definition)  
* @param cbdata - opaque pointer to users data to be returned with the callback.  
* @param info[] - optional array of info keys specifying the behavior of the recv operation. The info[] array is expected to be NULL for a normal recv, in which case the overall SCON level behavior (properties and configuration) is applied to the recv operation. However the caller may populate the array to request the library to perform a specific action or override existing upon receiving this specific message. Note that the current implementation does not support recv specific info keys. In the future the library may support recv specific info keys like:  
  1. key SCON_RECV_SEND_ACK = "scon.recv.send.ack"- receiver must send an ack for the message to the sender before posting the recv completion to the application.  
  2. key SCON_RECV_MAX = "scon.recv.max" - describes the maximum numbers of messages to be received for a persistent recv, setting this option avoids the need for the caller to cancel the receive.  
* @param ninfo - size of the info array (number of info keys)   

### Return Value
Returns success if the request was successfully parsed and queued for matching with the incoming messages.
### Detailed Flow  
This is an asynchronous call. The SCON library parses the request parameters, creates an internal request object, queues the request for further processing and returns. When the recv event fires the SCON library tries to match the newly posted receive request with the unmatched messages lying on its internal recv queue, if a match occurs the message is posted to the app by calling the callback. Also when a new message arrives on the SCON, it is matched with the posted recv requests and the corresponding completion callback is called when the tags match. The caller is responsible for releasing the message buffer  
### Errors  
Input error - invalid SCON   
The sending process is unreachable or died or is not a member of the SCON. The recv operation also fails if there is more than one recv for the same tag.