## IPv4 Addressing
* IP addresses are 32 bits in length
  * that means there are 2<sup>32</sup> available IP addresses on the internet (4,294,967,296 or ~4 billion IP's)
  * these were all used up years ago which led to IPv6 being developed
  * tricks to get around this limitation: NAT and subnet masks

### IP addresses have 2 parts
* Network number and Host number
* For example, you might have `192.168.1.45` which lives on the network `192.168.1.0` and the host portion is `45`.
* The **netmask** determines how many bits are devoted to the network and how many are devoted to the host.
