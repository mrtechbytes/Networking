# Lab: DHCP and Static Routing

## Objective
- To connect two LANs using static routing and configure DHCP to assign IP addresses to every PC in the networks.

## Topology
![topology_dhcp_static_routing](topology.png)

## Key Commands
- `ip route`: Adds a route to the routing table using the network address, subnet mask, and next hop.
- `ip dhcp pool`: Creates a DHCP pool where the router selects an IP address to assign to each end device.
- `network`: Selects the network address for the DHCP server.
- `default-router`: Sets the IP address of the router (default gateway).
- `dns-server`: Selects a DNS server.
- `domain-name`: Relates a domain name with the IP address of the DNS server.
- `ip dhcp excluded-address`: Defines the IP addresses that the server does not assign.

## What I Learned
- How to connect two LANs using static routing.
- How to assign IP addresses to end devices using a DHCP server.
