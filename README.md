# Cisco Multi-Branch Office Network (`Barrie-HQ` ↔ `Toronto-BR`)

A simulated enterprise multi-branch network built in **Cisco Packet Tracer** connecting a headquarters office (**Barrie-HQ**) and a remote branch office (**Toronto-BR**). This project demonstrates VLAN segmentation, 802.1Q trunking, Router-on-a-Stick inter-VLAN routing, dynamic OSPF routing, and extended Access Control List (ACL) security policies.

## Network Architecture & IP Plan

| Location | VLAN / Link | Subnet | Gateway / Router IP | Sample Host IP |
| :--- | :--- | :--- | :--- | :--- |
| **Barrie-HQ** | VLAN 10 (HR) | `192.168.10.0/24` | `192.168.10.1` | `192.168.10.10` (`HR-PC`) |
| **Barrie-HQ** | VLAN 20 (IT) | `192.168.20.0/24` | `192.168.20.1` | `192.168.20.10` (`IT-PC`) |
| **Barrie-HQ** | VLAN 30 (Guest) | `192.168.30.0/24` | `192.168.30.1` | `192.168.30.10` (`Guest-PC`) |
| **WAN Link** | HQ ↔ Branch | `10.0.0.0/30` | HQ: `10.0.0.1` / BR: `10.0.0.2` | — |
| **Toronto-BR** | Branch LAN | `192.168.40.0/24` | `192.168.40.1` | `192.168.40.10` (`Branch-PC`) |

### Devices Used
- **Routers:** `Barrie-HQ` (`2911`), `Toronto-BR` (`2911`)
- **Switches:** `HQ-SW1` (`2960-24TT`), `BR-SW1` (`2960-24TT`)
- **End Devices:** `HR-PC`, `IT-PC`, `Guest-PC` (Laptop), `Branch-PC`

## Key Tasks Completed
- **VLANs & Trunking (`HQ-SW1`):** Created VLAN `10 (HR)`, VLAN `20 (IT)`, and VLAN `30 (Guest)`, assigned access ports (`Fa0/1`–`Fa0/3`), and configured an 802.1Q trunk on `GigabitEthernet0/1` to `Barrie-HQ`.
- **Router-on-a-Stick (`Barrie-HQ`):** Configured subinterfaces (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.30`) with `dot1Q` encapsulation to provide default gateways and inter-VLAN routing.
- **Dynamic Routing (OSPF):** Enabled OSPF Process `1`, Area `0` on both `Barrie-HQ` and `Toronto-BR` over the `10.0.0.0/30` WAN link. Verified `FULL/DR` neighbor adjacency and end-to-end connectivity (`IT-PC` → `Branch-PC` with 0% packet loss).
- **Security (Extended ACL):** Authored and applied an inbound extended ACL (`BLOCK_GUEST`) on `Barrie-HQ` (`Gi0/0.30`) to block VLAN 30 (`Guest-PC`) from reaching HR (`192.168.10.0/24`), IT (`192.168.20.0/24`), and Branch (`192.168.40.0/24`) networks while permitting other traffic.

## Verification & Screenshots

### 1. Network Topology
![Network Topology](01-topology.png)

### 2. OSPF Neighbor Adjacency & Cross-Office Ping
`show ip ospf neighbor` confirming `FULL/DR` state (`192.168.40.1` via `10.0.0.2`) and `IT-PC` (`192.168.20.10`) successfully pinging `Branch-PC` (`192.168.40.10`).
![OSPF Neighbor and Ping](02-ospf-neighbor-ping.png)

### 3. Guest VLAN Isolation (`BLOCK_GUEST` ACL)
`Guest-PC` (`192.168.30.10`) blocked from reaching `192.168.10.10` (HR) and `192.168.40.10` (Branch) with `Destination host unreachable` replies from `192.168.30.1`.
![Guest ACL Blocked](03-guest-acl-blocked.png)

## How to Run This Lab
1. Open the `.pkt` topology file in **Cisco Packet Tracer**.
2. Wait ~30 seconds for Spanning Tree and OSPF neighbor adjacency (`FULL/DR`) to converge.
3. Open **Command Prompt** on `IT-PC` and run `ping 192.168.40.10` to verify cross-office routing.
4. Open **Command Prompt** on `Guest-PC` and run `ping 192.168.10.10` to verify ACL isolation.
