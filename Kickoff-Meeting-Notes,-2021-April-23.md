### Kickoff!

 - Introductions
     - [x] Jon Polom (Department of Defense; research engineer)
     - [x] Andrew Dunn (Department of Defense; research engineer)
     - [x] Robert Marko (Sartura; kernel devel)
     - [x] Luka Perkov (Sartura; principal)
     - [x] Jakov Petrina (Sartura; build system)
     - [x] Victor Tkachenko (NAG; lead engineer/product manager)
     - [x] Kishore Atreya (Marvell PLM)
     - [x] Steve Noble (amazon; DENT TSC lead)
     - [x] Sandeep Nagaraja (amazon; lead engineer)
     - [x] Michael Lane (amazon; principle TPM)
     - [x] Trishan de Lanerolle (Linux Foundation;TPM/Community lead for DENT)
     - [x] Celement Chang (Delta; BSP developer)
     - [x] Mingxi Kao (Alpha Networks)


### Concept
 - [Introduced here](https://lists.dent.dev/g/discuss-dev/message/32)
 - Interconnection to [Upstream Working Group](https://lists.dent.dev/g/discuss-dev/topic/82243172#38)
 - > With servers and workstations, we already are at the point that we exclude hardware with out-of-tree drivers. ([Donald Buczek](https://lists.dent.dev/g/discuss-dev/message/38))
 - Ideally we institute a framework where we are generalizing the features, and linking the features to dependent upstream actions.
     - The nature of this type of computing is that there is a pretty heavy dependency on vendor participation to enable these features
 - Historically DENT has had feature prioritization based on engineering, this group can be a place that we channel the marketing, product, and business development into a set of engineering prioritizations.


### Actions:

 - Inquire with LF about market research that exists already (Ray mentioned?)
     - specifically terminology/categorization for industrial verticles
 - Transition notes to:
     - getting into the repository (where?)
     - getting into a medium that is endorsed by LF
 - Marvell customer requirement research
     - (preliminary) roadmap developed
 - Where should the feature set be enumerated?
 - How to handle customer input and feedback?
   - "Feature requests"
   - should be event-based process, not time based
 - What should the process for prioritization of the features?
     - Member voting?
 - How do we enable people to take a feature, not priortized, and enable proof of concept creation for that feautre
     - We benefit __most__ by creating an ecosystem where development can occur ahead of 
 - What/Where is the DENT End User Advisory Board?
     - comprised of end users, not vendors, that are feeding interests into DENT
     - Ideally this is a place that provides some amount of "counting" and "magnitude" of interst
 - We need a proposal of the layers; and the temporality of interaction
     - Layers:
         - End User Advisory WG -> Feature WG -> Upstream WG -> TSC WG
     - Temporality:
         - product research, product development: temporality is _continual_
         - Feature/Upstream: temporality needs to be stepped (e.g. quarterly)
         - TSC/Release: temporality needs to be fixed stepped (e.g. quarterly)
 - Follow up with Testing working group for conventions


### Current features

* Static / Dynamic
* NetConf/OpenConfig – In FRR
* NAT-46,44, and PT
    * NAT on pure Layer-3 port
    * NAT on VLAN tagged port (bridge)
    * NAT support across LAG port
    * [ ] offloaded to hardware?
* Configuring 802.1q interface (IpRoute2, Ifupdown2)
    * Configure using IpRoute2
    * Configure using ifupdown2
    * [ ] just requires integration into DENT?
* configuring IP on 802.1Q interface
    * Configure using IpRoute2
    * Configure using ifupdown2
    * [ ] just requires integration into DENT?
* Routing on 802.1Q interface
    * Configure static routing using IpRoute2
    * Configure routing using FRR
    * [ ] just requires integration into DENT?
* PoE controller
    * Support for DNI platforms
    * Support for Accton platforms
    * Support for new ODM platforms
* Telemetry
    * Platform Telemetry
    * Network Telemetry
* Netconf
    * Netconf Edit
    * Netconf Get
    * Netconf replace
    * [ ] which implementation of NETCONF?
* gNMI
    * gNMI get
    * gNMI set
    * gNMI subscribe
    * gNMI response
* Configuration schema modelling
    * YANG modelling for platform
    * YANG modelling for Network
    * [ ] which YANG models/standards (IETF, IEEE, BBF, ...)?
* Dynamic Routing
    * Support for OSPF via FRR
    * Support for ISIS  via FRR
* Scale & Performance Improvements
    * Improve Firewall Scaling numbers
    * Improve Firewall Programming Performance
    * Resource management for ACLs
    * Add Flags to recognize LOCAL Ips
* Dataplane policing
    * BUM traffic Policing
    * Data packet policing
    * Control packet policing
* User application support
* Extend TC persistency tool for policers
* IPv6 parity with IPv4
    * [ ] offload to hardware?

### "New" features

 - 802.1x
     - hardware offload for EAP
 - OSPF --> this is a currently in development feature. Along with IS-IS
     - hardware offload for OSPF frames
     - adding peers via FRR?
     - probably more of having any requisite hardware accel functioning than just getting FRR working
 - port isolation
     - support for this without requiring many tc filter rules
 - packet capture
     - support to temporarely disable offloading so all packets can be captured
 - STP security
     - mstpd hardware offload for RSTP
     - "BPDU guard" : shut off port if BPDU frames received
     - "BPDU root guard" : allow BPDU but only if device not trying to become root
     - hardware offload for filtering BPDU frames
 - TCAM entry status
     - how many entries used/available

### Enabling things

 - code peer review
 - how often to rebase on upstream?

### Basic first steps

 1. categorize and understand feature
     - plain OS integration
       - ex: just add packages and integrate
       - most influence over this
     - requires changes to upstream package
       - ex: hostapd needs a feature added to support DENT feature using hostapd
     - requires changes to a vendor maintained chipset driver
       - ex: prestera-switchdev requires a new feature

 2. examine architecture of dependent pieces
     - how to integrate necessary changes?
     - how to architect changes in an upstreamable way?
     - assess influence in the dependent ecosystems

 3. what follows after examining architecture?