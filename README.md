# VLAN-Based Network Segmentation and Access Control

## Project Overview
This project demonstrates a secure departmental network designed and implemented using Cisco Packet Tracer.

The network contains three departments:
- HR – VLAN 10
- Finance – VLAN 20
- IT – VLAN 30

## Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- Virtual LAN (VLAN)
- 802.1Q Trunking
- Router-on-a-Stick
- Extended Access Control Lists (ACL)

## Key Features
- Department-wise network segmentation using VLANs.
- Inter-VLAN routing using Router-on-a-Stick.
- Restricted communication between HR and Finance.
- Allowed communication between IT and the other departments.
- Network connectivity verification using ping tests.

## Network Configuration
- Router: Cisco 2911
- Switch: Cisco 2960
- HR: 192.168.10.0/24
- Finance: 192.168.20.0/24
- IT: 192.168.30.0/24

## Testing
Ping tests were performed to verify successful and restricted communication between departments.

## Testing Results

The following connectivity tests were performed:

| Source | Destination | Result |
|---|---|---|
| HR | Finance | Blocked |
| Finance | HR | Blocked |
| HR | IT | Allowed |
| Finance | IT | Allowed |
| IT | HR | Allowed |
| IT | Finance | Allowed |

The results confirm that communication between HR and Finance is restricted, while communication with the IT department is permitted.

## Conclusion
Successfully implemented a segmented departmental network with controlled communication using VLANs and Extended ACLs in Cisco Packet Tracer.
