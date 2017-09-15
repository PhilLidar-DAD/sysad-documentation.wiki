# FreeNAS bare-metal servers
* These servers are used to run primary and backup storage for working data and raw data
  * One server runs the FTP storage and service in one compute node and one attached JBOD
  * One server with 4 attached JBODs runs the primary storage for working and live data
  * Two servers with five attached JBODs  each run the backup storage
  * Various pools with variable number of disks are used for storage.  

  > “FreeNAS is an operating system that can be installed on virtually any hardware platform to share data over a network. FreeNAS is the simplest way to create a centralized and easily accessible place for your data. Use FreeNAS with ZFS to protect, store, backup, all of your data. FreeNAS is used everywhere, for the home, small business, and the enterprise.   

  > ZFS is an enterprise-ready open source file system, RAID controller, and volume manager with unprecedented flexibility and an uncompromising commitment to data integrity. It eliminates most, if not all of the shortcomings found in legacy file systems and hardware RAID devices. Once you go ZFS, you will never want to go back.” 
- [FreeNAS.org](http://www.freenas.org)  

# Ceph Storage Server

* The Ceph storage backend of the LiPAD website is composed of the following
  * Ceph RADOS Gateway
  * Ceph Admin
  * Ceph Acces
  * Ceph Monitors
  * 5 Ceph OSD VM
    * Each OSD VM is attached to at most 10-15 3 or 4TB spinning hard disk drives  


   > “The power of Ceph can transform your organization’s IT infrastructure and your ability to manage vast amounts of data. If your organization runs applications with different storage interface needs, Ceph is for you! Ceph’s foundation is the Reliable Autonomic Distributed Object Store (RADOS), which provides your applications with object, block, and file system storage in a single unified storage cluster—making Ceph flexible, highly reliable and easy for you to manage.

   > Ceph’s RADOS provides you with extraordinary data storage scalability—thousands of client hosts or KVMs accessing petabytes to exabytes of data. Each one of your applications can use the object, block or file system interfaces to the same RADOS cluster simultaneously, which means your Ceph storage system serves as a flexible foundation for all of your data storage needs. You can use Ceph for free, and deploy it on economical commodity hardware. Ceph is a better way to store data.

   > By decoupling the namespace from the underlying hardware, object-based storage systems enable you to build much larger storage clusters. You can scale out object-based storage systems using economical commodity hardware, and you can replace hardware easily when it malfunctions or fails.” 
- [Ceph.com](http://ceph.com/ceph-storage/)
