# Enterprise Network Design and Security Implementation

**Author:** Katlego Tebele  
**Platform:** Cisco Packet Tracer

## Project overview

This project demonstrates the design, implementation and testing of a simulated enterprise network for Human Resources (HR), Finance and IT. The network uses VLAN segmentation, centralized network services, inter-VLAN routing and extended access control lists (ACLs) to isolate departments while maintaining access to a shared company server.

## Network topology

![Enterprise network topology](network-topology.png)

| Equipment | Quantity |
|---|---:|
| Cisco 2911 router | 1 |
| Cisco 2960 switches | 4 |
| Employee PCs | 6 |
| Company server | 1 |

## VLAN and IP addressing plan

| VLAN | Department | Subnet | Default gateway |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Server | 192.168.40.0/24 | 192.168.40.1 |

## Network implementation

- Configured departmental access ports and IEEE 802.1Q trunk links.
- Implemented Router-on-a-Stick using router subinterfaces for all four VLANs.
- Configured three DHCP pools on the router, excluding addresses .1 through .10 in each employee subnet.
- Verified six automatic DHCP bindings: .11 and .12 in each employee subnet.
- Assigned the company server a static IP address of `192.168.40.10`.
- Configured DNS to resolve `www.company.test` to the company server.
- Hosted an internal company website using HTTP and HTTPS services.

## Security implementation

Named extended IPv4 ACLs were applied inbound on the corresponding departmental router subinterfaces: `HR_ACL` on Gi0/0.10, `FINANCE_ACL` on Gi0/0.20 and `IT_ACL` on Gi0/0.30. Each ACL denies traffic from its department to the other two employee subnets and permits remaining IP traffic.

| Source | HR | Finance | IT | Company server |
|---|---|---|---|---|
| HR | Allowed | Blocked | Blocked | Allowed |
| Finance | Blocked | Allowed | Blocked | Allowed |
| IT | Blocked | Blocked | Allowed | Allowed |

These ACLs demonstrate basic departmental isolation, not a comprehensive production firewall policy.

## Testing and validation

| Test | Result |
|---|---|
| DHCP address allocation | Six automatic bindings verified |
| Inter-VLAN connectivity before ACLs | Successful on tested paths |
| Same-department connectivity after ACLs | Successful in all three departments |
| Cross-department ping tests after ACLs | All six tested directions blocked |
| Company server connectivity after ACLs | Successful from all three departments |
| Internal HTTP and HTTPS access after ACLs | Six successful tests, as reported during the lab |

Initial ping timeouts were observed on some permitted paths, consistent with ARP resolution; subsequent replies confirmed connectivity. Blocked paths returned destination-unreachable messages as expected.

## Technical skills demonstrated

- Enterprise LAN design and IPv4 subnetting
- Cisco IOS command-line configuration
- VLAN segmentation and trunking
- Inter-VLAN routing
- DHCP and DNS administration
- Extended ACL configuration
- Network troubleshooting and security validation

## How to run the project

1. Download `Company Topology.pkt` from this repository.
2. Open the file in Cisco Packet Tracer.
3. Inspect the router, switch and server configurations.
4. Use the employee PCs to test same-department and cross-department connectivity.
5. Open `http://www.company.test` or `https://www.company.test` in a simulated PC browser.

## Scope and future improvements

The completed project is an internal enterprise LAN simulation. NAT/PAT, external internet connectivity, switch port security, centralized logging and more restrictive service-specific ACLs are possible future enhancements and are not part of the current implementation.

## Author

Katlego Tebele — Network Engineering and Cybersecurity portfolio project.
