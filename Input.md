# Inputs

The input is defined in a predicate `packet/2` (i.e. a predicate called packet having arity 2), whose arguments are:
1. A Packet ID, which is an integer used to identify a packet (helpful for interpreting outputs)
2. A list defining the actual packet
  
  Each packet is defined as a list of values (in order): 
1. Adapter (Any character between 'A' and 'P', both inclusive).
2. Ethernet vlan id (Any integer between 1 to 999).
3. Ethernet protocol alias (Any one of arp, aarp, atalk, ipx, mpls, netbui, pppoe, rarp, sna, xns). Instead of a Hexadecimal value that is normally associated with a protocol, protocol aliases were considered for simplicity.
4. IPv4 source address (of the form 'xxx.xxx.xxx.xxx', where xxx denoted any integer between 0 to 255. For example, '172.17.23.54').
5. IPv4 destination address (of the form 'xxx.xxx.xxx.xxx', where xxx denoted any integer between 0 to 255. For example, '172.17.23.54').
6. IPv4 protocol ID (decimal value which specifies the protocol to which the packet belongs).
7. IPv4 protocol type (either of tcp or udp. The values tcp and udp have been treated as atoms).
8. Source TCP/UDP port number (an integer between 1 to 65535).
9. Destination TCP/UDP port number (an integer between 1 to 65535).
10. ICMP code (decimal value specifying the type of ICMP packet)
11. ICMP message (decimal value referring to the message carried by the ICMP packet).

**NOTE:** Packet contains ICMP code and msg only when ipv4 protocol id is 1 (which denotes that ipv4 datagram is ICMP type)

Examples:
- `packet(2,  ['D', 890, atalk,'172.17.2.19', '45.23.12.45',	 1, 	udp, 	90,		69,	 3, 9]).`
- `packet(3,  ['F', 700, ipx, 	'172.17.2.19', '172.17.2.13',	 34, 	tcp,	90,		80]).` 