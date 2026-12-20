# Small Enterprise Network Design

## Project Overview
A small enterprise network designed and configured using Cisco Packet Tracer. This project demonstrates fundamental networking, IPv4 subnetting, device configuration, network security, and connectivity testing.

## Network Equipment
- 1 × Cisco ISR 4321 Router
- 2 × Cisco Catalyst 2960 Switches
- 2 × PCs

## Network Design
![Small Enterprise Network Logical Topology](screenshots/logical-topology.png)
---
The network is divided into two separate IPv4 subnets using /26 subnetting. This allows each 
network to support additional devices as it grows. The Cisco ISR 4321 router connects the
two separate subnets through its GigabitEthernet interfaces. Because both networks are directly
connected to the router, communication between them does not require static routes.
---

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0/0 | 192.168.10.1/26 |
| SW1 | VLAN 1 | 192.168.10.2/26 |
| PC1 | FastEthernet0 | 192.168.10.10/26 |
| R1 | G0/0/1 | 192.168.20.1/26 |
| SW2 | VLAN 1 | 192.168.20.2/26 |
| PC2 | FastEthernet0 | 192.168.20.10/26 |

## Configuration and Security
- Configured router and switch hostnames.
- Configured IPv4 addresses and subnet masks.
- Configured default gateways.
- Enabled SSH version 2 for remote device management.
- Configured local user authentication.
- Configured console and privileged EXEC passwords.
- Generated RSA keys for SSH.

## Verification
Used Cisco IOS show commands to inspect and verify the network:

- `show ip interface brief`
- `show running-config`
- `show ip route`
- `show interfaces`
- `show ip ssh`

Successfully tested connectivity between devices on both networks using ping.

## Skills Demonstrated
- IPv4 addressing and /26 subnetting
- Cisco IOS command-line configuration
- Router and switch configuration
- SSH remote management
- Network troubleshooting
- Connectivity verification
- Technical documentation

## Project File
The Cisco Packet Tracer project file is included in this repository.
[View Project File](packet-tracer/small-enterprise-network.pkt)

## Documentation

Detailed configuration notes covering the router, switches, IPv4 addressing, SSH security, and network verification as well as my own personal reflection on the project.

[View Technical Configuration](documentation/technical-configuration.md)

[View Project Reflection](documentation/reflection.md)

## Project Screenshots

### Physical Network Layout

**Wiring Closet**

![Wiring Closet](screenshots/wiring-closet.png)

**Corporate Office**

![Corporate Office](screenshots/corporate-office.png)

### Network Verification

**Router Interface Status**

![Router Interfaces](screenshots/show-interfaces.png)

**Routing Table, SSH, Interface Brief**

![Routing Table](screenshots/show-ip-route-ssh-int-brief.png)

**Connectivity Test**

![Connectivity Test](screenshots/connectivity-test.png)
