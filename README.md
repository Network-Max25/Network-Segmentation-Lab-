# VLAN Segmentation & Redundancy Lab (Cisco Packet Tracer)

Subnetted 192.168.1.0/24 into four /26 VLANs with router-on-a-stick inter-VLAN routing and a DHCP pool per VLAN . Connectivity was verified with ICMP tests across all VLANs.

> **Note:** This is a simulated lab built in Cisco Packet Tracer. It is not a production deployment.

## Topology

<img width="1920" height="1140" alt="Screenshot 2026-12-04 080603" src="https://github.com/user-attachments/assets/58c8ff71-7f0e-4928-8aae-3d93952f7d44" />


- 1 router (`R1`), 1 switches (`SW1`), 4 end hosts per VLAN
- `R1` connects to `SW1` over an 802.1Q trunk

## Addressing Plan

| VLAN | Name    | Subnet           | Gateway       | DHCP Range                    |
|------|---------|------------------|---------------|-------------------------------|
| 10   | MGMT  | 192.168.1.0/26   | 192.168.1.1   | 192.168.1.10 - 192.168.1.62   |
| 20   | SECURITY  | 192.168.1.64/26  | 192.168.1.65  | 192.168.1.74 - 192.168.1.126  |
| 30   | IT  | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.138 - 192.168.1.190 |
| 40   | WORKSTATIONS  | 192.168.1.192/26 | 192.168.1.193 | 192.168.1.202 - 192.168.1.254 |

Each /26 provides 62 usable host addresses.

## Key Configuration

### Router-on-a-stick (R1)

interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.1.1 255.255.255.192

interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.1.65 255.255.255.192

interface GigabitEthernet0/0.30
encapsulation dot1Q 30
ip address 192.168.1.129 255.255.255.192

interface GigabitEthernet0/0.40
encapsulation dot1Q 40
ip address 192.168.1.193 255.255.255.192

### DHCP Pools

ip dhcp pool VLAN10
network 192.168.1.0 255.255.255.192
default-router 192.168.1.1

ip dhcp pool VLAN20
network 192.168.1.64 255.255.255.192
default-router 192.168.1.65

ip dhcp pool VLAN30
network 192.168.1.128 255.255.255.192
default-router 192.168.1.129

ip dhcp pool VLAN40
network 192.168.1.192 255.255.255.192
default-router 192.168.1.193


## Verification

| Test                       | Command / Action                  | Result |
|----------------------------|-----------------------------------|--------|
| VLANs created              | `show vlan brief`                 | Pass   |
| Trunk active               | `show interfaces trunk`           | Pass   |
| DHCP leases issued         | `show ip dhcp binding`            | Pass   |
| Inter-VLAN ping            | PC (VLAN 10) to PC (VLAN 20)      | Pass   |

## What I Learned

- How subnet boundaries map to VLANs and gateways
- How subinterfaces and 802.1Q tags allow one router link to serve multiple VLANs
- Hosts in vlan 1 could not receive IP addresses from DHCP server because the port connected to the pc was not configured in the right Vlan on the Office-SW1.After placement pc received ip address. 

## Possible Improvements
- Add redundancy switch and router 
- Add Rapid PVST+ and set the root bridge deliberately
- Add HSRP for gateway redundancy
- Add ACLs to restrict traffic between VLANs
  


