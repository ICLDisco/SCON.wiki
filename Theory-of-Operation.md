The overlay network should be created before starting communications. Each member of the SCON creates the SCON with the desired properties and capabilities by calling the create API provided by the SCON library. Each member process calls create independently and the library wires up the SCON as specified by the topology by coordinating among the participants. The default behavior is to make the SCON operational (send/recv messages) only when all the members call create, however the members may configure the SCON to become operational with available members and allow the remaining members to join the SCON as they call create.  

The following is the sequence of steps that a member process should perform to create and communicate on a SCON:  
1. Initialize the SCON library, optionally selecting the required topology, collective, analytics, QoS and other components by calling the init API.  
2. Create the SCON specifying the topology and other configuration information by calling the create API. The create API returns a handle/reference to the newly created SCON.  
3. Perform sends and recv operations using the respective send and recv APIs  
4. Broadcast messages and sychronize all or a subset of members using the xcast and barrier APIs  
5. Define and execute analytic workflow to reduce the data in flight using the analytics and workflow APIs  
6. Get/Set SCON configuration information using the get and set info APIs  
7. Delete the SCON using the delete API  
8. Finalize the SCON library using the finalize API.  
Operations 4-6 are optional as not all overlay networks require the data reduction or collectives. The SCON library provides generic extensible interface to perform the operations. The next sections describe each of the APIs in detail.

A member of a SCON is identified with its process identification(job/namespace and rank information). The SCON library only supports a single member per process on a SCON, in other words multiple threads of a single process cannot act as endpoints on a SCON. However a process can create multiple SCONs. 
 