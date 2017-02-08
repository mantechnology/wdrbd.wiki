##### ready
- 1:2 (3 node) replication Environment
- Windows Server 2008 R2(7,8,8.1,10,2012,2016) or higher 
- a replication volume(letter e:, size:5G) and meta-disk volume(letter f:, size 1G) must be prepared on all nodes
- each node should be connected to each other in physical LAN or VM Network Environment
- Configure IP Address / Host name (static IP Address is recommended)

##### install
- choose a 32 or 64 bit platform, and install a proper package.
- reboot required
  
##### config
- create drbd.conf file (Program Files\drbd\etc path), global_common.conf(Program Files\drbd\etc\drbd.d path), r0.res file (Program Files\drbd\etc\drbd.d path)
- edit r0.res : following example

        resource r0 {
                
                on node1 {
	     	        device    e  minor 2;
     		        disk      e;
     		        meta-disk f;
     		        address   10.10.0.1:7789;
                        node-id   0;
                }

                on node2  {
     	                device    e minor 2;
     	                disk      e;
     	                meta-disk f;
     	                address   10.10.0.2:7789;
                        node-id   1;
                }

                on node3  {
     	                device    e minor 2;
     	                disk      e;
     	                meta-disk f;
     	                address   10.10.0.3:7789;
                        node-id   2;
                }
                connection-mesh {
                        hosts node1 node2 node3;
                }
        }

- "minor 2" means volume index number.(c: volume is minor 0, d: volume is minor 1, and e: is minor 2)

**- Caution : meta disk is required with no file system(RAW volume).**

- node1,node2,node3 in the configurations means hostname.
- this should be done on each nodes.

##### Init meta-disk
- open a command line with **admin privilege (always required)**.
- drbdadm create-md r0 on each nodes


##### Initial Sync
- drbdadm up r0 on node1
- drbdadm up r0 on node2
- drbdadm up r0 on node3
- drbdadm status r0 on node1
- if next output is printed, two nodes is connected with Inconsistent disk state.

	    C:\Users\wdrbd>drbdadm status r0
	    r0 role:Secondary
  	      disk:Inconsistent
  	      node2 role:Secondary
    	        peer-disk:Inconsistent
              node3 role:Secondary
    	        peer-disk:Inconsistent
  
- next, do a initial full-sync on node1
- drbdadm primary --force r0

	    r0 role:Primary
  	      disk:UpToDate
  	      node2 role:Secondary
    	        replication:SyncSource peer-disk:Inconsistent done:95.68
              node3 role:Secondary
    	        replication:SyncSource peer-disk:Inconsistent done:95.22
  
- full-sync is progressed, finally sync will be done.

	    C:\Users\wdrbd>drbdadm status r0
	    r0 role:Primary
  	      disk:UpToDate
  	      node2 role:Secondary
    	        peer-disk:UpToDate
              node3 role:Secondary
    	        peer-disk:UpToDate 

- all node's disk states are UptoDate.
- Now, WDRBD start Replication


#### Switch-over
- drbdadm secondary r0 on node1
- drbdadm primary r0 on node2



