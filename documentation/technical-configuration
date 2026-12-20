# Technical Configuration Documentation

## Overview

This document outlines the Cisco IOS configuration used to build and secure the small enterprise network.

The network consists of one Cisco ISR 4321 router, two Cisco Catalyst 2960 switches, and two end devices.

The configuration covers:
- Device identification
- IPv4 addressing
- Interface configuration
- Network connectivity
- SSH remote management
- Device access security
- Configuration verification

## IP Addressing Configuration

The network uses two separate IPv4 subnets with a /26 prefix.

A /26 subnet mask provides 62 usable host addresses per network.

| Network | Subnet Mask | Default Gateway |
|---|---|---|
| Network 1 | 192.168.10.0/26 | 192.168.10.1 |
| Network 2 | 192.168.20.0/26 | 192.168.20.1 |

### Device Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0/0 | 192.168.10.1 |
| R1 | G0/0/1 | 192.168.20.1 |
| SW1 | VLAN 1 | 192.168.10.2 |
| SW2 | VLAN 1 | 192.168.20.2 |
| PC1 | FastEthernet0 | 192.168.10.10 |
| PC2 | FastEthernet0 | 192.168.20.10 |

## Router Configuration

The Cisco ISR 4321 router connects the two separate networks and allows communication between them.

### Basic Device Configuration

```cisco
enable
configure terminal
hostname R1
```

The hostname identifies the device on the network.

### Interface Configuration

```cisco
interface gigabitEthernet 0/0/0
ip address 192.168.10.1 255.255.255.192
no shutdown
exit

interface gigabitEthernet 0/0/1
ip address 192.168.20.1 255.255.255.192
no shutdown
exit
```

Each interface connects to a different subnet.

The `no shutdown` command enables the interface.

### SSH Configuration

```cisco
ip domain-name networkproject.local
crypto key generate rsa
ip ssh version 2

line vty 0 4
login local
transport input ssh
exit
```

SSH version 2 allows secure remote management of the router.

RSA keys are generated to support SSH authentication.

## Switch Configuration

Both Cisco Catalyst 2960 switches were configured with management IP addresses.

### SW1

```cisco
hostname SW1

interface vlan 1
ip address 192.168.10.2 255.255.255.192
no shutdown
exit

ip default-gateway 192.168.10.1
```

### SW2

```cisco
hostname SW2

interface vlan 1
ip address 192.168.20.2 255.255.255.192
no shutdown
exit

ip default-gateway 192.168.20.1
```

The management IP addresses allow the switches to be accessed remotely.

The default gateway allows management traffic to reach devices outside each switch's local subnet.

## Security Configuration

The router and switches were configured with:
- Privileged EXEC password protection using `enable secret`.
- Console authentication.
- Local user authentication.
- SSH version 2 for remote management.
- RSA key generation.


## Verification Commands

The following commands were used to verify the network configuration.

| Command | Purpose |
|---|---|
| `show ip int br` | Short form of "show ip interface brief" to displays interface IP addresses and status. |
| `show running-config` | Displays the active device configuration. |
| `show ip route` | Displays the router's routing table. |
| `show interfaces` | Displays interface information and statistics. |
| `show ip ssh` | Displays SSH configuration information. |

## Connectivity Testing

Connectivity was tested using the ping command from PC1.

The following tests were performed:

- PC1 to its default gateway: 192.168.10.1
- PC1 to PC2: 192.168.20.10

Successful ping responses confirmed connectivity between the two networks.

## Project Outcome

The completed network demonstrates:
- IPv4 addressing and subnetting.
- Router interface configuration.
- Switch management configuration.
- Communication between separate networks.
- SSH remote device management.
- Basic network security.
- Cisco IOS verification and troubleshooting.
