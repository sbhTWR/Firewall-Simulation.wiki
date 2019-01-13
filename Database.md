# Database predicates

For each of the packet parameters, there are various predicates, for each of the three behaviours: accept, reject and drop. This allows configuration to be done in such a manner that, for each parameter, the behaviour can be defined. This file is supposed to simulate the behaviour of a config.ini file for a firewall setup, based on the [Firewall rule language](https://www.ibm.com/support/knowledgecenter/en/SSB2MG_4.6.2/com.ibm.ips.doc/concepts/firewall_rules_language.htm) and [Firewall rule syntax](https://www.ibm.com/support/knowledgecenter/en/SSB2MG_4.6.2/com.ibm.ips.doc/references/firewall_rule_syntax.htm).

## Accept Predicates ##

#### Adapter clauses ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`accept_adapter/1` | Adapter ID (string) | Stores an adapter ID which is to be specified as accepted value. |
|`accept_adapter_l/1` | List of Adapter IDs (list of strings) | Stores a list of adapter IDs which are to be specified as accepted values. |
|`accept_adapter_r/2`| Min Adapter ID (string), Max Adapter ID (string) | Stores a range of adapter IDs (min value, max-value; both inclusive) which are to be specified as accepted values. |

#### Ethernet clauses ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`accept_ether_proto/1`| Protocol ID (alias) (atom) | Stores a protocol alias which is to be specified as accepted ethernet protocol.|
|`accept_ether_proto_l/1`| List of Protocol IDs (aliases) (list of atoms) | Stores a list of protocol aliases which are to be specified as accepted ethernet protocols.|
|`accept_ether_vid/1`| VLAN ID (number) | Stores an ethernet VLAN ID which is to be specified as an accepted ethernet VLAN ID.|
|`accept_ether_vid_r/2`| Min VLAN ID (number), Max VLAN ID (number)| Stores a range of VLAN IDs (min value, max-value; both inclusive) which are to be specified as accepted VLAN IDs.|
|`accept_ether_vid_proto/2`| VLAN ID, Protocol ID (alias) | Stores a VLAN ID and an associated protocol ID (alias) which together are to be specified as accepted combination of ethernet VLAN ID and protocol. |
|`accept_ether_vid_proto_l/2`| VLAN ID (number), List of Protovol IDs (aliases) (list of atoms) | Stores a VLAN ID and a list of associated protocol IDS (aliases) which together are to be specified as accepted combination of ethernet VLAN ID and protocols. |
|`accept_ether_vid_r_proto/3`| Min VLAN ID (number), Max VLAN ID (number), Protocol ID (alias) (atom)| Stores a range of VLAN IDs associated with a single protocol ID (alias) which together are to be specified as accepted combination of ethernet VLAN IDs and protocol. |
|`accept_ether_vid_r_proto_l/3`| Min VLAN ID (number), Max VLAN ID (number), List of Protocol IDs (aliases) (list of atoms)| Stores a range of VLAN IDs and a list of associated Protocol IDS (aliases) which together are to be specified as accepted combination of ethernet VLAN IDs and protocols. |

#### IPv4 Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`accept_ip_src_addr/1`| Source IPv4 address (string) | Stores a source IPv4 address which is to be specified as accepted IPv4 source address. |
|`accept_ip_src_addr_r/2`| Min Source IPv4 address (string), Max Source IPv4 address (string)| Stores a range of source IPv4 addresses which are to be specified as accepted IPv4 source addresses. |
|`accept_ip_dst_addr/1`| Destination IPv4 address (string)| Stores a destination IPv4 address which is to be specified as accepted IPv4 destination address. |
|`accept_ip_dst_addr_r/2`| Min Destination IPv4 address (string), Max Destination IPv4 address (string)| Stores a range of destination IPv4 addresses which are to be specified as accepted IPv4 destination addresses. |
|`accept_ip_addr/1`| IPv4 Address (string)| Stores an IPv4 address which is to be specified as an accepted IPv4 address (both source and destination). |
|`accept_ip_addr_r/2`| Min IPv4 Address (string), Max IPv4 Address (string)| Stores a range of IPv4 addresses which are to be specified as accepted IPv4 addresses (both source and destination). |
|`accept_ip_proto/1`| IPv4 Protocol ID (number)| Stores an IPv4 Protocol ID which is to be specified as an accepted IPv4 Protocol ID. |
|`accept_ip_src_dst_addr/2`| Source IPv4 address (string), Destination IPv4 address (string)| Stores a source IPv4 address and a destination IPv4 address which together are to be specified as accepted source and destination IPv4 addresses. |
|`accept_ip_src_dst_addr_proto/3`| Source IPv4 address (string), Destination IPv4 address (string), IPv4 Protocol number (number)| Stores a source IPv4 address and a destination IPv4 address along with an IPv4 Protocol ID, which together are to be specified as accepted source and destination IPv4 addresses. |
|`accept_ip_src_dst_addr_r/4`| Min Source IPv4 address (string), Max source IPv4 address (string), Min destination IPv4 address (string), Max destination IPv4 address (string)| Stores a range of source IPv4 addresses and a range of destination IPv4 addresses which together are to be specified as accepted source and destination IPv4 addresses. |
|`accept_ip_src_dst_addr_r/5`| Min Source IPv4 address (string), Max source IPv4 address (string), Min destination IPv4 address (string), Max destination IPv4 address (string), IPv4 Protocol ID (number)| Stores a range of source IPv4 addresses, a range of destination IPv4 addresses and an IPv4 protocol ID, which together are to be specified as accepted source and destination IPv4 addresses for a specific IPv4 Protocol ID. |

#### TCP/UDP Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`accept_tcp_src_port/1`| Source TCP Port number (number)| Stores a source TCP Port number which is to be specified as an accepted source TCP Port number.|
|`accept_tcp_dst_port/1`| Destination TCP Port number (number)| Stores a destination TCP Port number which is to be specified as an accepted destination TCP Port number.|
|`accept_tcp_src_dst_port/2`| Source TCP Port number (number), Destination TCP Port number (number)| Stores a source TCP Port number and a destination TCP Port number which together are to be specified as accepted source TCP Port number and destination TCP Port number. |
|`accept_udp_src_port/1`| Source UDP Port number (number)| Stores a source UDP Port number which is to be specified as an accepted source UDP Port number. |
|`accept_udp_dst_port/1`| Destination UDP Port number (number)| Stores a destination UDP Port number which is to be specified as an accepted destination UDP Port number. |
|`accept_srp_src_dst_port/2`| Source UDP Port number (number), Destination UDP Port number (number)| Stores a source UDP Port number and a destination UDP Port number which together are to be specified as accepted source UDP Port number and destination UDP Port number. |

#### ICMP Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`accept_icmp_type/1`| ICMP protocol type (number)| Stores an ICMP protocol type which is to be specified as an accepted ICMP protocol type.|
|`accept_icmp_code/1`| ICMP message code (number)| Stores an ICMP message code which us to be specified as an accepted ICMP message code.|
|`accept_icmp_type_code/1`| ICMP protocol type (number), ICMP message code (number)| Stores an ICMP protocol type and an ICMP message code which together are to be specified as accepted ICMP protocol type and ICMP message code.|

## Reject Predicates ##

#### Adapter clauses ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`reject_adapter/1` | Adapter ID (string) | Stores an adapter ID which is to be specified as rejected value. |
|`reject_adapter_l/1` | List of Adapter IDs (list of strings) | Stores a list of adapter IDs which are to be specified as rejected values. |
|`reject_adapter_r/2`| Min Adapter ID (string), Max Adapter ID (string) | Stores a range of adapter IDs (min value, max-value; both inclusive) which are to be specified as rejected values. |

#### Ethernet clauses ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`reject_ether_proto/1`| Protocol ID (alias) (atom) | Stores a protocol alias which is to be specified as rejected ethernet protocol.|
|`reject_ether_proto_l/1`| List of Protocol IDs (aliases) (list of atoms) | Stores a list of protocol aliases which are to be specified as rejected ethernet protocols.|
|`reject_ether_vid/1`| VLAN ID (number) | Stores an ethernet VLAN ID which is to be specified as an rejected ethernet VLAN ID.|
|`reject_ether_vid_r/2`| Min VLAN ID (number), Max VLAN ID (number)| Stores a range of VLAN IDs (min value, max-value; both inclusive) which are to be specified as rejected VLAN IDs.|
|`reject_ether_vid_proto/2`| VLAN ID, Protocol ID (alias) | Stores a VLAN ID and an associated protocol ID (alias) which together are to be specified as rejected combination of ethernet VLAN ID and protocol. |
|`reject_ether_vid_proto_l/2`| VLAN ID (number), List of Protovol IDs (aliases) (list of atoms) | Stores a VLAN ID and a list of associated protocol IDS (aliases) which together are to be specified as rejected combination of ethernet VLAN ID and protocols. |
|`reject_ether_vid_r_proto/3`| Min VLAN ID (number), Max VLAN ID (number), Protocol ID (alias) (atom)| Stores a range of VLAN IDs associated with a single protocol ID (alias) which together are to be specified as rejected combination of ethernet VLAN IDs and protocol. |
|`reject_ether_vid_r_proto_l/3`| Min VLAN ID (number), Max VLAN ID (number), List of Protocol IDs (aliases) (list of atoms)| Stores a range of VLAN IDs and a list of associated Protocol IDS (aliases) which together are to be specified as rejected combination of ethernet VLAN IDs and protocols. |

#### IPv4 Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`reject_ip_src_addr/1`| Source IPv4 address (string) | Stores a source IPv4 address which is to be specified as rejected IPv4 source address. |
|`reject_ip_src_addr_r/2`| Min Source IPv4 address (string), Max Source IPv4 address (string)| Stores a range of source IPv4 addresses which are to be specified as rejected IPv4 source addresses. |
|`reject_ip_dst_addr/1`| Destination IPv4 address (string)| Stores a destination IPv4 address which is to be specified as rejected IPv4 destination address. |
|`reject_ip_dst_addr_r/2`| Min Destination IPv4 address (string), Max Destination IPv4 address (string)| Stores a range of destination IPv4 addresses which are to be specified as rejected IPv4 destination addresses. |
|`reject_ip_addr/1`| IPv4 Address (string)| Stores an IPv4 address which is to be specified as an rejected IPv4 address (both source and destination). |
|`reject_ip_addr_r/2`| Min IPv4 Address (string), Max IPv4 Address (string)| Stores a range of IPv4 addresses which are to be specified as rejected IPv4 addresses (both source and destination). |
|`reject_ip_proto/1`| IPv4 Protocol ID (number)| Stores an IPv4 Protocol ID which is to be specified as an rejected IPv4 Protocol ID. |
|`reject_ip_src_dst_addr/2`| Source IPv4 address (string), Destination IPv4 address (string)| Stores a source IPv4 address and a destination IPv4 address which together are to be specified as rejected source and destination IPv4 addresses. |
|`reject_ip_src_dst_addr_proto/3`| Source IPv4 address (string), Destination IPv4 address (string), IPv4 Protocol number (number)| Stores a source IPv4 address and a destination IPv4 address along with an IPv4 Protocol ID, which together are to be specified as rejected source and destination IPv4 addresses. |
|`reject_ip_src_dst_addr_r/4`| Min Source IPv4 address (string), Max source IPv4 address (string), Min destination IPv4 address (string), Max destination IPv4 address (string)| Stores a range of source IPv4 addresses and a range of destination IPv4 addresses which together are to be specified as rejected source and destination IPv4 addresses. |
|`reject_ip_src_dst_addr_r/5`| Min Source IPv4 address (string), Max source IPv4 address (string), Min destination IPv4 address (string), Max destination IPv4 address (string), IPv4 Protocol ID (number)| Stores a range of source IPv4 addresses, a range of destination IPv4 addresses and an IPv4 protocol ID, which together are to be specified as rejected source and destination IPv4 addresses for a specific IPv4 Protocol ID. |

#### TCP/UDP Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`reject_tcp_src_port/1`| Source TCP Port number (number)| Stores a source TCP Port number which is to be specified as an rejected source TCP Port number.|
|`reject_tcp_dst_port/1`| Destination TCP Port number (number)| Stores a destination TCP Port number which is to be specified as an rejected destination TCP Port number.|
|`reject_tcp_src_dst_port/2`| Source TCP Port number (number), Destination TCP Port number (number)| Stores a source TCP Port number and a destination TCP Port number which together are to be specified as rejected source TCP Port number and destination TCP Port number. |
|`reject_udp_src_port/1`| Source UDP Port number (number)| Stores a source UDP Port number which is to be specified as an rejected source UDP Port number. |
|`reject_udp_dst_port/1`| Destination UDP Port number (number)| Stores a destination UDP Port number which is to be specified as an rejected destination UDP Port number. |
|`reject_srp_src_dst_port/2`| Source UDP Port number (number), Destination UDP Port number (number)| Stores a source UDP Port number and a destination UDP Port number which together are to be specified as rejected source UDP Port number and destination UDP Port number. |

#### ICMP Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`reject_icmp_type/1`| ICMP protocol type (number)| Stores an ICMP protocol type which is to be specified as an rejected ICMP protocol type.|
|`reject_icmp_code/1`| ICMP message code (number)| Stores an ICMP message code which us to be specified as an rejected ICMP message code.|
|`reject_icmp_type_code/1`| ICMP protocol type (number), ICMP message code (number)| Stores an ICMP protocol type and an ICMP message code which together are to be specified as rejected ICMP protocol type and ICMP message code.|

## Drop Predicates ##

#### Adapter clauses ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`drop_adapter/1` | Adapter ID (string) | Stores an adapter ID which is to be specified as an adapter ID to be dropped. |
|`drop_adapter_l/1` | List of Adapter IDs (list of strings) | Stores a list of adapter IDs which are to be specified as adapter IDs to be dropped. |
|`drop_adapter_r/2`| Min Adapter ID (string), Max Adapter ID (string)| Stores a range of adapter IDs (min value, max-value; both inclusive) which are to be specified as adapter IDs to be dropped. |

#### Ethernet clauses ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`drop_ether_proto/1`| Protocol ID (alias) (atom)| Stores a protocol alias which is to be specified as ethernet protocol to be dropped.|
|`drop_ether_proto_l/1`| List of Protocol IDs (aliases) (list of atoms)| Stores a list of protocol aliases which are to be specified as ethernet protocols to be dropped.|
|`drop_ether_vid/1`| VLAN ID (number)| Stores an ethernet VLAN ID which is to be specified as an ethernet VLAN ID to be dropped.|
|`drop_ether_vid_r/2`| Min VLAN ID (number), Max VLAN ID (number)| Stores a range of VLAN IDs (min value, max-value; both inclusive) which are to be specified as  VLAN IDs to be dropped.|
|`drop_ether_vid_proto/2`| VLAN ID (number), Protocol ID (alias) (atom)| Stores a VLAN ID and an associated protocol ID (alias) which together are to be specified as a combination of ethernet VLAN ID and protocol to be dropped. |
|`drop_ether_vid_proto_l/2`| VLAN ID (number), List of Protovol IDs (aliases) (list of atoms)| Stores a VLAN ID and a list of associated protocol IDS (aliases) which together are to be specified as a combination of ethernet VLAN ID and protocols to be dropped. |
|`drop_ether_vid_r_proto/3`| Min VLAN ID (number), Max VLAN ID (number), Protocol ID (alias) (atom)| Stores a range of VLAN IDs associated with a single protocol ID (alias) which together are to be specified as a combination of ethernet VLAN IDs and protocol to be dropped. |
|`drop_ether_vid_r_proto_l/3`| Min VLAN ID (number), Max VLAN ID (number), List of Protocol IDs (aliases) (list of atoms)| Stores a range of VLAN IDs and a list of associated Protocol IDS (aliases) which together are to be specified as combination of ethernet VLAN IDs and protocols to be dropped. |

#### IPv4 Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`drop_ip_src_addr/1`| Source IPv4 address (string)| Stores a source IPv4 address which is to be specified as IPv4 source address to be dropped. |
|`drop_ip_src_addr_r/2`| Min Source IPv4 address (string), Max Source IPv4 address (string)| Stores a range of source IPv4 addresses which are to be specified as IPv4 source addresses to be dropped. |
|`drop_ip_dst_addr/1`| Destination IPv4 address (string)| Stores a destination IPv4 address which is to be specified as IPv4 destination address to be dropped. |
|`drop_ip_dst_addr_r/2`| Min Destination IPv4 address (string), Max Destination IPv4 address (string)| Stores a range of destination IPv4 addresses which are to be specified as IPv4 destination addresses to be dropped. |
|`drop_ip_addr/1`| IPv4 Address (string)| Stores an IPv4 address which is to be specified as an IPv4 address (both source and destination) to be dropped. |
|`drop_ip_addr_r/2`| Min IPv4 Address (string), Max IPv4 Address (string)| Stores a range of IPv4 addresses which are to be specified as IPv4 addresses (both source and destination) to be dropped. |
|`drop_ip_proto/1`| IPv4 Protocol ID (number)| Stores an IPv4 Protocol ID which is to be specified as an IPv4 Protocol ID to be dropped. |
|`drop_ip_src_dst_addr/2`| Source IPv4 address (string), Destination IPv4 address (string)| Stores a source IPv4 address and a destination IPv4 address which together are to be specified as source and destination IPv4 addresses to be dropped. |
|`drop_ip_src_dst_addr_proto/3`| Source IPv4 address (string), Destination IPv4 address (string), IPv4 Protocol number (number)| Stores a source IPv4 address and a destination IPv4 address along with an IPv4 Protocol ID, which together are to be specified as source and destination IPv4 addresses to be dropped. |
|`drop_ip_src_dst_addr_r/4`| Min Source IPv4 address (string), Max source IPv4 address (string), Min destination IPv4 address (string), Max destination IPv4 address (string)| Stores a range of source IPv4 addresses and a range of destination IPv4 addresses which together are to be specified as source and destination IPv4 addresses to be dropped. |
|`drop_ip_src_dst_addr_r/5`| Min Source IPv4 address (string), Max source IPv4 address (string), Min destination IPv4 address (string), Max destination IPv4 address (string), IPv4 Protocol number (number)| Stores a range of source IPv4 addresses, a range of destination IPv4 addresses and an IPv4 protocol ID, which together are to be specified as source and destination IPv4 addresses for a specific IPv4 Protocol ID to be dropped. |

#### TCP/UDP Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`drop_tcp_src_port/1`| Source TCP Port number (number)| Stores a source TCP Port number which is to be specified as a source TCP Port number to be dropped.|
|`drop_tcp_dst_port/1`| Destination TCP Port number (number)| Stores a destination TCP Port number which is to be specified as a destination TCP Port number to be dropped.|
|`drop_tcp_src_dst_port/2`| Source TCP Port number (number), Destination TCP Port number (number)| Stores a source TCP Port number and a destination TCP Port number which together are to be specified as source TCP Port number and destination TCP Port number to be dropped. |
|`drop_udp_src_port/1`| Source UDP Port number (number)| Stores a source UDP Port number which is to be specified as a source UDP Port number to be dropped. |
|`drop_udp_dst_port/1`| Destination UDP Port number (number)| Stores a destination UDP Port number which is to be specified as a destination UDP Port number to be dropped. |
|`drop_srp_src_dst_port/2`| Source UDP Port number (number), Destination UDP Port number (number)| Stores a source UDP Port number and a destination UDP Port number which together are to be specified as source UDP Port number and destination UDP Port number to be dropped. |

#### ICMP Predicates ####

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
|`drop_icmp_type/1`| ICMP protocol type (number)| Stores an ICMP protocol type which is to be specified as an ICMP protocol type to be dropped.|
|`drop_icmp_code/1`| ICMP message code (number)| Stores an ICMP message code which is to be specified as an ICMP message code to be dropped|
|`drop_icmp_type_code/1`| ICMP protocol type (number), ICMP message code (number)| Stores an ICMP protocol type and an ICMP message code which together are to be specified as ICMP protocol type and ICMP message code to be dropped.|
