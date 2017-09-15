
# Internal and External Domain Name Servers
* Domain Name servers translate domain names to IP Addresses so that websites and other services may be accessible through a domain name instead of typing and memorizing IP addresses for each service
BIND9 Server is used to provide this service
* The ISC BIND Nameserver. BIND (Berkeley Internet Name Domain) is an implementation of the DNS protocols and provides an openly redistributable reference implementation of the major components of the Domain Name System, including: Domain Name System server. [Bind9.net](www.bind9.net)
* Separate servers are serving internal IP addresses for the internal network and external IP addresses for the external users.
* Both external and internal DNS servers have primary and secondary nodes that provide fail-over should one become unavailable.
* For the internal DNS servers, BIND serves as DNS resolver and Authoritative DNS server
* A resolver is a program that resolves questions about names by sending those questions to appropriate servers and responding appropriately to the servers’ replies. In the most common application, a web browser uses a local stub resolver library on the same computer to look up names in the DNS. That stub resolver is part of the operating system. (Many operating system distributions use the BIND resolver library.) The stub resolver usually will forward queries to a caching resolver, a server or group of servers on the network dedicated to DNS services. Those resolvers will send queries to one or multiple authoritative servers in order to find the IP address for that DNS name.
* An authoritative DNS server answers requests from resolvers, using information about the domain names it is authoritative for.  You can provide DNS services on the Internet by installing this software on a server and giving it information about your domain names.
* The external DNS servers are only authoritative servers and uses the internal DNS servers to resolve other IP addresses not in the scope of its authority.

# Internal Dynamic Host Configuration Protocol servers
* DHCP - dynamic host configuration protocol allows IP addresses to be dynamically assigned to hosts
* ISC-DHCP is used to provide DHCP to the network
* It is in the same server as the internal DNS service
* LAN clients automatically have their host name registered in the DNS

# Reverse Proxy and Load-balancers
* Nginx is used to provide virtual hosts and cache/proxy requests to individual services hosted internally.
* Haproxy is used to handle incoming requests and terminate the SSL connections and  load-balance the incoming connections to the nginx reverse proxies.
* Haproxy and nginx are installed in fail-over configuration using *keepalived* 

# Internal proxy servers
* Squid is used to provide internet access to LAN workstations and filter accessible websites
* Haproxy is used in front of squid to load balance among squid-proxy cache instances.
