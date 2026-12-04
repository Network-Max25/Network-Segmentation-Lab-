# VLAN Segmentation & Redundancy Lab (Cisco Packet Tracer)

Subnetted 192.168.1.0/24 into four /26 VLANs with router-on-a-stick inter-VLAN routing and a DHCP pool per VLAN . Connectivity was verified with ICMP tests across all VLANs.

> **Note:** This is a simulated lab built in Cisco Packet Tracer. It is not a production deployment.

## Topology

<img width="1920" height="1200" alt="Screenshot 2026-12-03 195423" src="https://github.com/user-attachments/assets/d22e76d7-da8a-4fc1-842f-013609a137f8" />

- 1 router (`R1`), 2 switches (`SW1`, `SW2`), 4 end hosts per VLAN
- `R1` connects to `SW1` over an 802.1Q trunk
- `SW1` and `SW2` are joined by a 2-link EtherChannel (`Po1`)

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
| EtherChannel bundled       | `show etherchannel summary`       | Pass   |
| DHCP leases issued         | `show ip dhcp binding`            | Pass   |
| Inter-VLAN ping            | PC (VLAN 10) to PC (VLAN 20)      | Pass   |
| Redundancy (link failure)  | Shut one port-channel member link | [Result] |

Screenshots are in [`/screenshots`](screenshots/).

## What I Learned

- How subnet boundaries map to VLANs and gateways
- How subinterfaces and 802.1Q tags allow one router link to serve multiple VLANs
- [A real issue you hit and fixed, e.g., "Hosts in VLAN 30 failed to get an IP because the trunk did not allow the VLAN."]

## Possible Improvements

- Add Rapid PVST+ and set the root bridge deliberately
- Add HSRP for gateway redundancy
- Add ACLs to restrict traffic between VLANs

## Files

