Network Components:
* Firewall
  * These are small compute nodes with the following
    * 8GB of System RAM
    * 8 cores Intel Atom CPUs
    * 2 x 60GB SSDs in RAID 1 Mirror
    * 10GB Supermicro (Intel) NICs
    * Housed in a 1U Supermicro Chassis
* Storage Servers and attached JBODs
  * The storage servers have:
    * Intel Xeon CPUs with 12-32 Cores each
    * 48GB to 512GB of system RAM
    * Varied amount of attached JBODs
    * 64/128/256GB SSD root drives in RAID 1 mirror
* FreeNAS Bare-metal and Virtual Machines
* Ceph Storage VMs housed in one Data Server
* Compute nodes	
  * 64GB RAM, 24 CPUs each compute node
  * Two Compute nodes are allocated to the following services in failover mode:
    * Active Directory servers
    * External DNS server
    * Internal DNS server
    * Reverse Proxy Load Balances (haproxy and nginx)
    * Internal Squid Proxy and Proxy Load Balancers servers
  * One compute node is used to run the following:
    * Internal networked license servers for GIS Applications
  * Two compute nodes are allocated to run:
    * Automation VMs
	  * Flood models / predictions
      * Rain level monitoring
      * File verification
  * The remaining compute nodes are used to run:
      * The LiPAD production/live website
      * LiPAD development testing and staging servers
      * Database servers accompanying their respective services
      * Postgres SQL servers
      * MariaDB SQL servers
      * Monitoring and logging VMs
      * Zabbix Web based monitoring
      * ELK Stack
