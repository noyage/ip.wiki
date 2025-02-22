## IPv4 Addressing
* Every host on a network has a unique IP
* IP addresses are 32 bits in length
  * that means there are 2<sup>32</sup> available IP addresses on the internet (4,294,967,296 or ~4 billion IP's)
  * these were all used up years ago which led to IPv6 being developed
  * tricks to get around this limitation: NAT and subnet masks

### IP addresses have 2 parts
* Network number and Host number
* For example, you might have `192.168.1.45` which lives on the network `192.168.1.0` and the host portion is `45`.
* The **netmask** determines how many bits are devoted to the network and how many are devoted to the host.

## Old School Class
### **Class C networks**
* `/24` networks
* 1st (3) octets for networks, last octet for hosts
* since the last 8-bits are designated for hosts, we are limited to 2<sup>7</sup> hosts on a `/24` network
* which means 2<sup>24</sup> or ~16M networks
* lots of networks w/ 256 total IP's in the net

### Class B networks
* `/16`
* 16 bits for network, 16 bits for hosts (65536 networks and 65536 hosts)

### Class A networks
* `/8`
* first 8 bits for networks, last 24 bits for hosts
* tons of hosts on a network

## Example `/24`
![192-168-56-net.png](https://github.com/noyage/ip/blob/main/192-168-56-net.png)
![192-168-56-net.png](https://github.com/noyage/ip/blob/main/192-168-56-net.png)