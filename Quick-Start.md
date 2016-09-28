##### ready
- 2 node replication Environment
- Windows Server 2008 R2(7,8,8.1,10) or higher 
- a replication volume(letter e:, size:5G) and meta-disk volume(letter f:, size 1G) must be prepared on node1/node2
- each node should be connected to each other in physical LAN or VM Network Environment
- Configure IP Address / Host name (static IP Address is recommended)

##### install
- choose a 32 or 64 bit platform, and install a proper package.
- reboot required
  
##### config
- create drbd.conf file (Program Files\drbd\etc path), global_common.conf(Program Files\drbd\etc\drbd.d path), r0.res file (Program Files\drbd\etc\drbd.d path)
- according to next configuration, edit r0.res

        resource r0 {
                disk { 
                     resync-rate 100M;
                }
                on node1 {
	     	        device    e  minor 2;
     		        disk      e;
     		        meta-disk f;
     		        address   10.10.0.1:7789;
                }

                on node2  {
     	                device    e minor 2;
     	                disk      e;
     	                meta-disk f;
     	                address   10.10.0.2:7789;
                }

        }

- "minor 2" means volume index number.(c: volume is minor 0, d: volume is minor 1, and e: is minor 2)

**- Caution : meta disk is required with no file system(RAW volume).**

- node1,node2 in the configurations means hostname.
- this should be done on each nodes.
- and **you should do it "drbdcon /nagle_disable r0". (disable TCP nagle config)**

##### init
- open command line with **admin privilege (always required)**.
- drbdadm create-md r0 on each nodes
- at this point, initialize is done.

##### operate
- drbdadm up r0 on node1
- drbdadm up r0 on node2
- drbdadm status r0
- if next output is printed, two nodes is connected with Inconsistent disk state.

	    C:\Users\wdrbd>drbdadm status r0
	    r0 role:Secondary
  	      disk:Inconsistent
  	      node2 role:Secondary
    	        peer-disk:Inconsistent

- next, initial full-sync on node1
- drbdadm primary --force r0

	    r0 role:Primary
  	      disk:UpToDate
  	      node2 role:Secondary
    	        replication:SyncSource peer-disk:Inconsistent done:0.68

- full-sync is progressed, finally sync will be done.

	    C:\Users\wdrbd>drbdadm status r0
	    r0 role:Primary
  	      disk:UpToDate
  	      node2 role:Secondary
    	        peer-disk:UpToDate


- node1,node2 disk states are UptoDate.
- Now, enjoy your WDRBD's life.



