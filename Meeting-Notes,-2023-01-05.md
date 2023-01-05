
DENT Roadmap and Feature Working Group

===
  

2023 January 23

# Attendees

- [x] Taras Chornyi (PLVision)
- [ ] Mickey Rachamim (Marvell)
- [ ] Jon Polom (Department of Defense; research engineer)
- [ ] Robert Marko (Sartura; kernel devel)
- [ ] Luka Perkov (Sartura; principal)
- [ ] Jakov Petrina (Sartura; build system)
- [ ] Pavo Banicevic (Sartura)
- [ ] Kishore Atreya (Marvell PLM)
- [ ] Steve Noble (Amazon; DENT TSC lead)
- [ ] Sandeep Nagaraja (amazon; lead engineer)
- [ ] Vincent Tong (amazon)
- [ ] Carl Roth (Amazon)
- [x] Taskin Ucpinar (Amazon)
- [ ] Sridhar Rao (LF)
- [ ] Dean Lee (Keysight)
- [ ] Elad Nachman (Marvell)
- [ ] Liao Lawrence (Delta)

# Agenda


1) Release date for DENTv3 (Feb 2023)
2) Review DENTv3 features
3) Possible tasks for LF internship program


# DENT feature per release

| **“Arthur” Release (v1) Q4 2020** 	| **“Beeblebrox” Release (v2) Q1 2022**  	| **“C” Release (v3) (Jan 2023)** 	|
|-----------------------------------	|----------------------------------------	|---------------------------------	|
| L2 Bridging                       	| ACL Scale/Performance/goto             	| 802.1x                            |
| IPv4 Forwarding                   	| NAT v4-v4                              	| Configuration persistency       	|
| STP/RSTP                          	| Port Isolation                         	|                                   |
| VRRP                              	| Policer / Storm Control                	|                                 	|
| LLDP                              	| OSPF/ISIS                              	|                                 	|
| LAG/LACP                          	| NAT on VLAN tagged port (bridge)       	|                                 	|
| L3 ECMP                           	| Dev Link local Trap/Hard Drop counters 	|                                 	|
| BGP                               	| PoE controller                         	|                                 	|
| L2/L3/L4 ACL (TC-Flower)          	| BUM traffic policing                   	|                                 	|
| Control plane Policer             	| Data packet policing                   	|                                 	|
|                                   	| Control packet policing                	|                                 	|

# Marvell V4 driver feature

 - IPv6
 - VRF 
 - MDB Offloading
 - IGMP Snooping
 - DHCP Reply (Client mode) 
 - DHCP Relay - option 82 
 - QoS 
 - Egress ACL 
 - Egress Policer
 - Realtime COPP settings  
 - IPv6 DHCP (Relay/Reply) 
 - Static 802.3ad Link-Agg  
 - Mirroring on Egress  
 
# Test Cases status


# Internship program

- possible areas:
    - vendor agnostic feature implementation:
        - Wireguard or any other VPN?
        - Web UI? Cockpit plugins
    - Simulation?
        GNS3 integration
    - Virtual testbed
        - OTG intergration
    - CI pipelines

Mentors: We need to get them first
Google Summer of code (need to prepare materials till END of this month)
LF internship?

3m duration full time 40h per week 
6m part-time

Logistics? how we can provide the environment 




# .1X status update  
- https://lists.dent.dev/g/tsc/topic/95810463 
- No test cases planned for C release. Should we drop this feature? or delay the release?

# TC persistency: 
 - code accepted.
 - Test cases not available yet


# Action items: 

- [ ] Start tread in the mailing list about D features and the overall roadmap for Dent
- [ ] Mentors: We need to get them first
