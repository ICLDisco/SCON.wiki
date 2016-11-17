Welcome to the SCON wiki!

# Overview
The SCalable Overlay Network (SCON) provides high speed, reliable, resilient communication services at scale for management and monitoring tools and utilities operating at the system and job level. The SCON primarily provides scalable command dissemination, inflight data reduction and reliable event notification capabilities. Today, most system and job management systems have their own integrated overlay network or leverage off the shelf TBONs (Tree Based Overlay Network) like MRNET or leverage MPI libraries for communications at scale. The existing off the shelf TBONs do not address the scalability, reliability and resilience requirements of exascale systems.  The goal of this project is to provide a common, reliable, resilient and highly scalable (exascale) overlay network service that can be used by any cluster management/control system or applications.  
The SCON provides point to point and collective communications. The SCON collective operations are limited to broadcast (or xcast) and barrier (or all-gather), which are the most common operations in management and tool programs. The SCON consciously does not mimic the rich set of collective operations provided by the MPI and other parallel programming libraries in order to keep it simple.  
The SCON provides the following services:  
1. Scalable Collectives  
2. Multiple/flexible topology support - tree, adhoc mesh, unstructured and user specified topologies  
3. Multi fabric support - both high speed fabrics and ethernet.  
4. Inflight data reduction - provides workflow and analytics for reducing/processsing data inflight.  
5. Message Priorities  
6. Reliable Message Delivery (both pt to pt and broadcast).  
7. Fault tolerance and resilience  
The SCON will be provided as a shared library with a flexible and extensible interface. A system management application can create a single/multiple SCONs. Each SCON operates independently whether created by a single or multiple applications. The management and coordination of operations of multiple SCONs (i.e. authentication and access control, message prioritization, fabric selection etc) are beyond the scope of control of the SCON library itself, one can build a SCON service that is responsible for such operations in which case all applications needing SCON will request the service for SCON services which in turn calls the SCON library.The following is an example list of applications needing SCON services:  
Systems management  
1. RAS monitoring and control  
2. Scalable diagnostics  
3. Failure management  
Resource manager for job management  
1. Job launch and wire up  
2. Job control    
3.  Monitoring job specific RAS and execution data.  
Tools  
1. Parallel debugging tools  
2. Performance monitoring  
3. Power monitoring  
4. Utilities like runtime error detection, collective correctness checkers and admin tools.  
Other  
1. Parallel I/O services.  
2. MPI Standard in/out/err forwarding  
3. Scalable Identity services  

