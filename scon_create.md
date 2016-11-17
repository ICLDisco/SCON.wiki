## SCON Creation
**`scon_handle_t scon_create`**`(`  
                                 `scon_proc_t procs[],`  
                                 `size_t nprocs,`  
                                 `scon_info_t info[]`,  
                                 `size_t ninfo`,  
                                 `scon_create_cbfunc_t cbfunc`,  
                                 `void *cbdata)`  
                           
### Description
Create a SCON with the specified members and the specified configuration returning a handle (reference) for the newly created SCON.  This is an asynchronous function, the library calls the completion callback once the SCON is wired up and its configuration is verified across participants.
### Arguments
* @param procs - array of member processes participating in the SCON. Three methods to specify the members are supported:   
  1. specify member processes explicitly by populating the procs array.  
  2. set procs to NULL which means all ranks of this job are members of the SCON. It is not required for the caller to explicitly specify the job information. The SCON library obtains the job information from PMIx by default, in the absence of a PMIx client/server the caller must provide the job info directly using the job info keys, or topology info keys or point to a file where the SCON library can obtain that information.  
  3. set procs to NULL and populate the master process info (SCON_MASTER_PROC) key, this is for cases where the required SCON config info is provided to a designated process such as rank 0 and the rest of the processes are told the identity of that master process.  
* @param nprocs - size of the procs array (num procs), should be 0 if procs is NULL.  
* @param info[] - optional array of info keys specifying the SCON configuration information - i.e. properties and capabilities. Default values are used for required info keys that are not set by the caller. Below is a sample list of info keys relevant to the create call. Please refer to scon.h for the complete list of info keys supported by the library.  
  1. key SCON_TOPO_TYPE = "scon.topo.type" - describes the SCON topology, value is a enum scon_topo_type_t which consists of values SCON_TOPO_BINOM_TREE, SCON_TOP_RADIX_TREE, SCON_TOPO_DEBRUJIN_MESH and SCON_TOPO_USER_DEFINED
  2. key SCON_MASTER_PROC = "scon.topo.master" - describes the master process for the SCON, value of this key is the master scon_proc_t  
  3. key SCON_SELECTED_FABRICS = "scon.fabrics.sel" - describes the physical fabrics to transport messages, value is a string i.e. a comma separated list of required fabrics.
  4. key SCON_CREATE_TIMEOUT = "scon.create.timeout" - describes the time out for the create operation, value is an uint32 representing the timeout in milli seconds.  
  5. key SCON_RECV_QUEUE_LENGTH = "scon.recv.queue.length" - All messages sent to a member process are queued by the SCON library until a matching recv request is posted by the application. This info key specifies the maximum number of incoming messages that can be queued internally by the SCON, the value of this key is uint32 greater than 0.
* @param ninfo - size of the info array (num info)  
* @param cbfunc - completion callback. The status of the create operation, the handle (reference) to the scon  and the caller's callback data are returned to the caller.  
* @param cbdata - opaque pointer to users data to be returned with the callback.   

### Return Value
Returns a handle (uint32 reference) to the newly created SCON if successful else returns SCON_HANDLE_INVALID in the event an error. The calling process must use the provided handle to perform subsequent operations on the SCON.  

### Algorithm/Flow  
The library completes the local creation steps which involves creating a scon object, selecting the required frameworks and plugins for topology, collectives etc. Creation also involves wiring up the SCON i.e. obtaining the peer contact information,  contacting the peers and completing the initial handshake. The initial create handshake consists of all members exchanging their scon handles and verifying consistent configuration. By default SCON create operation is successful only when all member processes participate in the initial handshake. However the application can override this behavior by specifying a timeout (provide SCON_CREATE_TIMEOUT), in which case the SCON library waits for  all the members to join the create handshake until the create timeout fires at which point it completes the create handshake and informs the caller about the partial create. The SCON library by default assumes that all members have created the SCON consistently with identical properties and capabilities, so it does not explicitly verify configuration across members. However the calling application may request (for debug purposes) the library to verify consistent SCON configuration during create by setting the SCON_CREATE_VERIFY_CONFIG ("scon.create.verify.config") key to true.  
### Errors  
SCON creation could fail in the event that all members have not participated in the create handshake, or a member is unreachable. SCON create can fail if the configuration is not consistent across participants.  The operation can also fail in the event, the library cannot support the requested topology or other capabilities or properties.