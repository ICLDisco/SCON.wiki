## SCON Initialization
**`scon_status_t scon_init`**`(`  
                         `scon_info_t info[],`    
                         `size_t ninfo)`  
### Description
A blocking function to initialize the SCON library - allocates globals and initializes required frameworks.  

### Arguments
@param info[] - optional array of info keys that specify the frameworks and plugins to be initialized. If set to NULL  all frameworks and plugins are initialized and the selection of the specific plugins happens during SCON create. Supports multi-select frameworks. Refer to scon.h for definition of types (scon_info struct) and the supported info keys and return values. Below is a sample info keys applicable to the init api.
* key SCON_INIT_TOPO_LIST = "scon.init.topo.list" - value of this key is a string that is a concatenation of the required topologies separated by a comma. The caller may query the SCON library to obtain the list of available topologies and specify the key accordingly.  

Similar info keys to select specific QoS, collective algorithms, transport frameworks would be supported as a usage taking advantage of such options arises. The idea is to provide the flexibility for the application to initialize only the frameworks and plugins that it plans to use thus reducing the memory foot print and isolating itself from errors from unused components.  

@param ninfo - size of the info array (number of info keys)   

### Return Value
Returns success if the init was successful or the error encountered.  

### Details
The SCON library must be initialized before creating SCON by each SCON process. Initialization involves initializing the globals and the SCON MCA framework itself and other support frameworks like the topology, collectives, workflow, analytics, transports, point to point messaging, QoS framework and the errmgr and state frameworks. The user has the option to initialize a subset of frameworks and plugins using info keys as described above. 
 
### Errors 
Input error - bad or unsupported info keys 
Out of memory  
Requested frameworks/plugins unavailable