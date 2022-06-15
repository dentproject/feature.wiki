
DENT Roadmap and Feature Working Group

===
  

2022 June 9

# Attendees

- [x] Taras Chornyi (PLVision; switchdev developer)
- [ ] Mickey Rachamim (Marvell)
- [ ] Jon Polom (Department of Defense; research engineer)
- [ ] Robert Marko (Sartura; kernel devel)
- [ ] Luka Perkov (Sartura; principal)
- [ ] Jakov Petrina (Sartura; build system)
- [ ] Pavo Banicevic (Sartura)
- [ ] Kishore Atreya (Marvell PLM)
- [x] Steve Noble (amazon; DENT TSC lead)
- [ ] Sandeep Nagaraja (amazon; lead engineer)
- [ ] Vincent Tong (amazon)
- [ ] Carl Roth (Amazon)
- [x] Taskin Ucpinar (Amazon)
- [x] Sridhar Rao (LF)

# Agenda

- new features requests:

    - .1x with RADIUS
        - need to check with Sartura about it
    - E2E Remote managment framework
        - Deploy
        - Update
        - Configure
        - OpenConfig?
    - slim mode?
    - A/B partitions?
        - inband updates
        - rollback
        - upgrade procedure
    - inband managment
      - ONIE support ?
      - OS support?
    - New build system
        - onl base system is complex 
        - repitable builds
        - flexible configuration 
        - support for custom kernel
        - support for platform 
        - support for smaller image size(current size 500M)
        
        possible candidates:
            - replica
            - yocto
            - buidroot ...

    - MRP (Media redundancy protocol)






-   Vendor switchdev features support for C-release

    - Support for BR_LOCKED flag offload (dataplane support from Marvell planned)
        - do we need to backport kernel support for 5.15?
            - it is better to stay with 5.15. 
            - if there is someone to backport it we are ok.
    - IGMP snooping  (dataplane support from Marvell planned)
    - Static IPv6 routing (offloading support from Marvell planned)

- 802.1x

    - Sartura starting development on a dot1x authenticator daemon
    - Possibly early preview in January of 2022? 
    - Need to develop "high level design" documentation for discussion
    - Need FDB locking support (starting from LK 5.18). 
        - Do we need to backport it to 5.15 or to move dentOS to 5.18?

- C-Release feature list
	- Interface configuration management (will we have contribution from DoD?)
	- priority should be to provide verified options with documentation:
		- networkd
		- ifupdown2
    - Security
	    - 802.1x
		    - authenticator for wired connectivity
		    - MAC Address Bypass (MAB)
		    - EAP TLS
		    - RADIUS assigned VLANs
	    - RADIUS
		    - "RadSec" TLS tunnel for RADIUS
        - STP security
            - BPDU guard ( **guard on** or **guard off**) 
            - kernel do  support per-VLAN STP but limited, RSTP only
                - need to propose extending the kernel to address this shortcoming
            - need configuration documentation for `networkd`, `ifupdown2`

    - DHCP snooping, relay or forwarding
        - Need `tc` rule developed to trap/block DHCP responses and offers
        - Need to set these rules on certain ports (unauthorized ports) and not set on others (authorized ports)
        - DHCP relay
        - Forward DHCP request to RADIUS
        - Potential upstream projects to add features to:
            - systemd
            - ISC DHCPD
    - IGMP snooping ( dataplane support from Marvell planned)
        - Needs multicast querier support as well
        - Need a use case contributed (DoD will supply)
    - IPv6
        - Static IPv6 routing offloading support from Marvell planned
        - Router Advert (RA) guard
        - MLD snooping?
    - sflow
        - port statistics reporting
    - Wireguard


- Offer replica-based "alternate" release flavor

- Begin moving dentOS to replica for build system (do we have an owner and disigion for this?)
- Additional community feature release built with replica with in kernel BSP (no ONL) for supported hardware

- TC persistence

	- Amazon developed persistence tool
	- iptables does not work with switchdev -- use TC for ACLs
	-  `tc flower` rules for ACLs and mimic iptables rules
	- support for raw TC rules not a main interface
	- Kind of like iptables-save iptables-load; not a persistent daemon
	- tc rules get accelerated by the switch ASIC
	- somewhat vendor specific idioms for adding tc rules
	- there is a finite rule limit the ASIC supports but tc rule usage is not 1:1


  

# Actions

- [ ] Need to develop specifications for 802.1x driver portion

- [ ] Amazon will provide source for TC persistence tool for review by working group members
- [ ]  Get updates from Sartura about .1x implementation 

- [ ]  Need to get info from Marvell/Nvidia about IPv6 features supported
