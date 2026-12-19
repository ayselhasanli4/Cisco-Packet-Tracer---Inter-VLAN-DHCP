# Inter-Network Routing & DHCP Lab (Cisco Packet Tracer)

Configuration of inter-network routing and automatic IP assignment (DHCP) between two subnets (`192.168.1.0/24` and `192.168.2.0/24`) using router **R-1**.

## Topology

![Topology](topology.png)

## Addressing & Services

| Device / Subnet | Interface / Pool | IP / Range | Default Gateway |
| :--- | :--- | :--- | :--- |
| **R-1** | `GigabitEthernet0/0` | `192.168.1.1/24` | — |
| **R-1** | `GigabitEthernet0/1` | `192.168.2.1/24` | — |
| **SW-1** | Management (`VLAN 1`) | `192.168.1.2/24` | `192.168.1.1` |
| **SW-2** | Management (`VLAN 1`) | `192.168.2.2/24` | `192.168.2.1` |
| **DHCP Pool `LAN1`** | `192.168.1.0/24` | Dynamic lease (e.g. `192.168.1.13`) | `192.168.1.1` |
| **DHCP Pool `LAN2`** | `192.168.2.0/24` | Dynamic lease (e.g. `192.168.2.11`) | `192.168.2.1` |

## Key Fixes & Verification

- Resolved switch management IP conflicts so gateway addresses remained free on `R-1`.
- Verified directly connected routes (`show ip route`) and active DHCP leases (`show ip dhcp binding`).
- Tested end-to-end connectivity from **PC5** to its local gateway (`192.168.2.1`), remote gateway (`192.168.1.1`), and **PC0** (`192.168.1.13`).
- Sent PDU packets across PCs and verified that all PCs are connected and able to communicate with each other.
- Saved running configuration (`write memory`) and project file (`inter-vlan-dhcp-lab.pkt`).

## Repository Files

- `inter-vlan-dhcp-lab.pkt` — Packet Tracer topology and saved configuration
- `topology.png` — Network topology screenshot
- `README.md` — Project documentation
