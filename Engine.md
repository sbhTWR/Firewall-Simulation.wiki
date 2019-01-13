This is the driver code of the simulator. The decision on whether a packet should be accepted, rejected or dropped occurs here. The order of evaluation is such that rejection chack has highest priority and acceptance check has lowest priority. In case all checks fail, the default behaviour is to drop the packet. 

| Predicate | Parameter(s) | Description |
| :---: | :---: | :--- |
| `rejected/2` | Packet header (list), rejection message (string) | Notifies that a packet has been rejected by displaying a corresponding rejection message |
| `dropped/1` | Packet header (list) | Notifies that a packet has been dropped silently |
| `accepted/1` | Packet header (list) | Notifies that a packet has been accepted |
| `check_accept/2` | Packet ID (number), Packet header (list) | Evaluates whether a packet should be accepted |
| `check_drop/2` | Packet ID (number), Packet header (list) | Evaluates whether a packet should be dropped |
| `check_reject/2` | Packet ID (number), Packet header (list) | Evaluates whether a packet should be rejected |
| `decide/2` | Packet ID (number), Packer header (list) | Evaluates whether a packet should be rejected, dropped or accepted |