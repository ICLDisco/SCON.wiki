## SCON Get Info
**`scon_status_t scon_get_info`**`(`  
                                 `scon_handle_t scon_handle,`    
                                 `scon_info_t info[]`,  
                                 `size_t ninfo`)
                                   
                           
### Description
Query function (blocking call) to get information about a SCON or (SCONs). A member process or a non member process with appropriate privileges can query about a SCON. A prospective member process can also query the library about the supported configuration before creating the SCON. Queries to get information about SCON properties and configuration and that of the  underlying physical network or physical network abstraction are supported by calling into the underlying module query functions.
### Arguments
* @param scon_handle - handle to the SCON whose information is being queried. If an invalid handle is given then the query applies to all the SCONs that the process is a member. If no SCONs exist then the query is applied to obtain supported configuration information.  
* @param info[] - array of info keys that specifies what info is being queried and how to return the requested information. It is required for the caller to specify if the memory for the requested information was preallocated by the caller or should the library allocate a memory blob to hold the requested information. If the library is required to allocate memory for the return info then the caller's info array must contain an element with the info key SCON_QUERY_RETURN_INFO_PTR and an element with the info key SCON_QUERY_RETURN_INFO_SIZE. In any case the caller is responsible for freeing the memory containing the return info (i.e. the query response). The following are the info keys that are applicable to the query interface.
 1. key SCON_QUERY_KEY_NAME = "scon.query.key.name" - describes the key or group of keys requested in the query interface. Value of this key is a string an info key name which can be any of the supported keys or a group of keys (for eg SCON_QUERY_INFO_ALL ("scon.query.info.all")  - to request all relevant info, SCON_QUERY_TOPO_ALL "scon.query.topo.all"- to request all topology info, SCON_INFO_MASTER to query the identity of the master process.). The info[] param can contain more than one element with this key.
 2. key SCON_QUERY_RET_INFO_PTR = "scon.query.ret.info.ptr" - describes the address of the return info buffer. Value is a 64 bit ptr, if the ptr is set to NULL, then the library allocates the return info blob, sets the value of this key to the address of that blob. The info[] array should contain only one element with this key.
 3. key SCON_QUERY_RET_INFO_SIZE = "scon.query.ret.info.size" - describes the size of the return info array. If the return info blob is allocated by the caller, then the value of this key is set to the size of that blob. The library sets the value of this key equal to the number of info elements in the return info that it has allocated for the response.
* @param ninfo - size of the info array (num info)  

### Return Value
Returns success if the request was parsed successfully and the requested info is available and the library is able to return the requested info successfully i.e. the caller has allocated adequately large buffer to hold the info.  

### Algorithm/Flow  
The query request is first parsed to check if the keys that are queried are valid and supported, ensures that the caller has provided valid return blob information and that the preallocated blob is sufficiently large to hold the request info. For information that is not stored at the SCON layer, the library queries the underlying components and blocks until a response is received from them. Once all the requested information is available, it is returned to the caller as an info blob (could be preallocated by the caller or allocated by the library). The size and location of the return info blob is updated accordingly in the original info buffer. It is the responsibility of the caller to free the return info blob.

### Errors
Input error - unsupported or invalid info queries.  
Out of memory - The library is unable to return all the requested info because the preallocated return info blob is not large enough.  
Information unavailable - all or part of the requested information is unavailable. 
