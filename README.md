# Inter-VLAN Routing Lab

##  Project Overview

This project demonstrates how to configure Inter-VLAN Routing using the Router-on-a-Stick method in Cisco Packet Tracer.

The goal is to allow devices in different VLANs to communicate with each other through a single physical router interface using 802.1Q encapsulation.

##  Technologies Used

- Cisco Packet Tracer
- Cisco Router 2911
- Cisco Switch 2960
- VLANs
- IEEE 802.1Q
- Router-on-a-Stick
- Inter-VLAN Routing

##  Network Topology

(screenshots/network-topology.png)
The network consists of:
- 1 Router (R1)
- 1 Switch (SW1)
- 2 PCs (PC1 and PC2)

##  VLAN Configuration

| VLAN ID | Name | Network | Gateway |
|---|---|---|---|
| 10 | SALES | 10.0.10.0/24 | 10.0.10.1 |
| 20 | IT | 10.0.20.0/24 | 10.0.20.1 |
| 99 | NATIVE | Not assigned | Not assigned |

##  IP Addressing

| Device | VLAN | IP Address | Default Gateway |
|-----|----|------------|-----------|
| PC1 | 10 | 10.0.10.10 | 10.0.10.1 |
| PC2 | 20 | 10.0.20.10 | 10.0.20.1 |

##  Configuration Steps

1. Create VLANs on the switch.
2. Assign access ports to their respective VLANs.
3. Configure a trunk link between the switch and router.
4. Configure Native VLAN 99.
5. Create router subinterfaces.
6. Configure 802.1Q encapsulation.
7. Assign gateway IP addresses to the router subinterfaces.
8. Configure IP addresses on end devices.

##  Testing and Verification

The following commands were used to verify the configuration:

**On the Switch:**

show vlan brief
show interfaces trunk


**On the Router:**

show ip interface brief


**Connectivity Test:**

ping 10.0.20.10
ping 10.0.10.10

##  Results

Successful ping communication between PC1 (VLAN 10) and PC2 (VLAN 20) confirmed that Inter-VLAN Routing was working correctly.

##  Learning Objectives

Through this project, I learned how to:

- Create and manage VLANs.
- Configure Access and Trunk ports.
- Understand Native VLANs.
- Configure Router Subinterfaces.
- Implement 802.1Q Encapsulation.
- Enable communication between different VLANs.
- Verify network connectivity using Cisco IOS commands.

##  Project Environment

Built and tested using Cisco Packet Tracer.
