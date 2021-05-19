DENT Roadmap and Feature Working Group
===

*Date ---* 2021 May 13
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

### Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [ ] Andrew Dunn (Department of Defense; research engineer)
 - [x] Robert Marko (Sartura; kernel devel)
 - [x] Luka Perkov (Sartura; principal)
 - [x] Jakov Petrina (Sartura; build system)
 - [x] Victor Tkachenko (NAG; lead engineer/product manager)
 - [x] Kishore Atreya (Marvell PLM)
 - [x] Taras Chornyi (PL Vision; switchdev developer)
 - [x] Steve Noble (amazon; DENT TSC lead)
 - [x] Sandeep Nagaraja (amazon; lead engineer)
 - [ ] Michael Lane (amazon; principle TPM)
 - [x] Trishan de Lanerolle (Linux Foundation;TPM/Community lead for DENT)
 - [ ] Celement Chang (Delta; BSP developer)
 - [ ] Mingxi Kao (Alpha Networks)
 - [ ] Richard Herwig (Whole Foods; bare metal switching)
 - [x] Lawrence Liao (Delta)


### Agenda

 - Reminder about new meeting day/time on Thursdays at 10:00 ET / 07:00 PT
 - Discuss Kanban board: https://jira.dent.dev/secure/RapidBoard.jspa?rapidView=2&selectedIssue=DRB-9
 - Feature acceptance criteria and process
 - Identify if any features slated for C-release can be pulled ahead to fill in gaps in next release created by removing gNMI, netconf and YANG from B-release
 - Reminder about Upstream Working Group kickoff on Monday, 10 May at 10:00 ET / 7:00 PT


### "B Release" features (2021)

 - ~~Static / Dynamic~~
 - **NetConf/OpenConfig – In FRR** (removed from release)
 - NAT-46,44, and PT
   - NAT on pure Layer-3 port
   - NAT on VLAN tagged port (bridge)
   - NAT support across LAG port
 - Configuring 802.1q interface (IpRoute2, Ifupdown2)
   - Configure using IpRoute2
   - Configure using ifupdown2
 - configuring IP on 802.1Q interface
   - Configure using IpRoute2
   - Configure using ifupdown2
 - Routing on 802.1Q interface
   - Configure static routing using IpRoute2
   - Configure routing using FRR
 - PoE controller
   - Support for DNI platforms
   - Support for Accton platforms
   - Support for new ODM platforms
 - Telemetry
   - Platform Telemetry
   - Network Telemetry
 - **Netconf** (removed from release)
   - Netconf Edit
   - Netconf Get
   - Netconf replace
   - [ ] which implementation of NETCONF?
 - **gNMI** (removed from release)
   - gNMI get
   - gNMI set
   - gNMI subscribe
   - gNMI response
 - **Configuration schema modelling** (removed from release)
   - YANG modelling for platform
   - YANG modelling for Network
   - [ ] which YANG models/standards (IETF, IEEE, BBF, ...)?
 - Dynamic Routing
   - Support for OSPF via FRR
   - Support for ISIS  via FRR
 - Scale & Performance Improvements
   - Improve Firewall Scaling numbers
   - Improve Firewall Programming Performance
   - Resource management for ACLs
   - Add Flags to recognize LOCAL Ips
 - Dataplane policing
   - BUM traffic Policing
   - Data packet policing
   - Control packet policing
 - User application support
 - Extend TC persistency tool for policers
 - IPv6 parity with IPv4
 - Network Access Control/802.1x


### "C Release" features

 - RADIUS and TACACS+ authentication
 - 802.1br
 - Port Security
   - Sticky MAC
   - MAC limit
   - MAC Address Bypass
 - Port Isolation
 - Packet Capture
   - support to temporarily disable offloading so all packets can be captured
 - STP/RSTP
   - mstpd hardware offload for RSTP
   - "BPDU guard" : shut off port if BPDU frames received
   - "BPDU root guard" : allow BPDU but only if device not trying to become root
 - TCAM or ACL monitoring
   - how many entries used/available
 - ZTP

### "D Release" features

 - Captive Portal
 - MCLAG
 - RSPAN/ERSPAN, PBR
 - QoS (L2/L3) for VoIP, LLDP-MED
 - MACsec
 - VRF

### "E Release" features

 - IPFIX/sFlow
 - Web UI
 - Stacking
 - IPSec
 - Secure Storage/Encrypted Image

# Actions

 - Dent Features working group weekly call scheduling
 - Delta to provide POE controller software specification
 - Amazon to supply PoE daemon requirements (Steve Noble)

# POE high level
 - Software is split into three components typically:
     - CLI/Management interface
     - Southbound interface interacting with MCU/firmware (poke the firmware to make configuration changes)
     - MCU firmware, responsible for interacting with the hardware itself (typically proprietary)

# 802.1x
 - Moved to "B Release"
 - Marvell will develop low level driver support
 - Sartura will develop userspace component

# Feature development process thoughts
 - How to ingest new feature requests? Who can submit?
     - Consider board direction (enterprise/edge)
 - How are feature requests added to release map?
 - Board engagement for staff and resource the development when unfilled gap?
 - TSC should do technical feasibility study to qualify feature (ex: driver, kernel implications)
 - Board can't enforce accountability among participants
 - TSC could decide ownership/responsibility of a feature
 - Give recommendation for feature set, time frame and prioritization

# Actions
 - Write down roadmap and feature working group charter
 - Public facing issue tracker (github makes sense?) for submission of issues
     - Recommend: tagging issues as new feature on dentOS repo
