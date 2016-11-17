## SCON Receive Cancel
**`scon_status_t scon_recv_cancel`**`(`  
                                 `scon_handle_t scon_handle,`  
                                 `scon_proc_t *sender,`   
                                 `scot_msg_tag_t tag)`                 
### Description
Cancel a previously posted persistent recv for the specified tag from the sender on the SCON.
### Arguments
* @param scon_handle - The handle (reference) to the SCON.  
* @param sender - pointer to the sending process, should be same as that of the original recv request.
* @param tag - The tag of the message to cancel (tags 1-100 are reserved for system defined messages).  

### Return Value
Synchronous function call that cancels the recv and returns success if the corresponding recv request was found.
### Detailed Flow  
This API is provided to cancel persistent receives, when the application no longer needs to process the messages or it wants to posts a new receive request for that message (i.e. a new callback function/handler). The library matches the cancel request with the previously posted recv requests (or requests) and deletes them. 
### Errors  
Input error - invalid SCON or the sender is not a member of the SCON or the matching recv request was not found.