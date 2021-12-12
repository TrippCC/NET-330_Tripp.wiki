# Colon Hex Notation: 

* Colon hexadecimal notation.
   * Each group of 16 bits is written in hexadecimal, with a colon separating each group
       * Ex. 69DC : 8864 : FFFF : FFFF : 0000 : 1280 : 8C0A : FFFF

# Zero Compression
* Note leading zeros can be omitted 
   * Old: 3ffe:1900:4545:0003:0200:f8ff:fe21:67cf
   * New: 3ffe:1900:4545:3:200:f8ff:fe21:67cf
* A double colon (::) can be used once in an address to replace multiple fields of zeros. This is known as Zero Compression.
   * Old: fe80:0:0:0:200:f8ff:fe21:67cf
   * New: fe80::200:f8ff:fe21:67cf

# IPv6 address dissection:  
* The first 48 bits are part of the Routing Prefix. The next 16 are the Subnet ID and the last 64 are the Interface Identifier 
* 16 bits of subnet is equivalent to IPv4’s Class B Network. Using these subnet bits, an  organization can have another 65 thousands of subnets which is by far, more than enough.

# IPv6 Subnetting:
* Can further subnet the network beyond 16 bits of Subnet ID, by borrowing host bits; but it is recommended that 64 bits should always be used for hosts addresses because auto-configuration requires 64 bits.

# SLAAC:
IPv6 does not use DHCP!
* Instead, we can build our own IPv6 address:
   * Get the network ID from the router.
   * Generate our own host ID (usually via our MAC address).
* But MAC addresses are only 48 bits!
   * So we add FFFE between the OUI and the unique identifier to create our 64-bit host ID.
   * The seventh bit in the OUI is then inverted (0 becomes 1, 1 becomes 0)
# EUI-64
the host can set it own interface identifier using SLAAC, existing IPv4 address or Link local address.

# ICMPv6
ICMP works much the same in IPv6 as it does in IPv4

* ICMPv6 Types
   * A total of 256 different possible message types can be defined for each of ICMPv4 and ICMPv6. The Type field that appears in the header of each 
message specifies the kind of ICMP message. 
   * In ICMPv4 there is no relationship between Type value and message type; in ICMPv6 error messages have a Type value of 0 to 127, 
informational messages 128 to 255.

Type 133: Router Solicitation
* Sends it to ff02::2
* Routers respond

Type 134: Router Advertisement
* Clients receive RA from routers