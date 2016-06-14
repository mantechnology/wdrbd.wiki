##### Ready
- 2 node replication Environment
- Windows Server 2008 R2(7,8,8.1,10) or higher 
- each node should have a replication volume(e:)
- each node should be connected to each other physical LAN or VM Network Environment
- IP Address / Host name is configured. (static IP Address is recommended)

##### install
- choose a 32 or 64 bit platform, and install a proper package.
- reboot required
  
##### config
- open program files/drbd/etc/drbd.d/r0.res file, if doesn't exist, rename a r0.res.sample to r0.res
- according to next configuration, edit r0.res

_resource r0 {_
  _on node1 {_
     _device    e  minor 2;_
     _disk      e;_
     _meta-disk m "c:/r0_meta.vhd";_
     _address   10.10.0.244:7789;_
  _}_

  _on node2  {_
     _device    e minor 2;_
     _disk      e;_
     _meta-disk m "c:/r0_meta.vhd";_
     _address   10.10.0.246:7789;_
  _}_
_}_



##### init

##### operate

##### trouble shooting