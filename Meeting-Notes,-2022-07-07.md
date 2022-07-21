
DENT Roadmap and Feature Working Group

===
  

2022 July 7

# Attendees

- [x] Taras Chornyi (PLVision; switchdev developer)
- [x] Mickey Rachamim (Marvell)
- [ ] Jon Polom (Department of Defense; research engineer)
- [ ] Robert Marko (Sartura; kernel devel)
- [ ] Luka Perkov (Sartura; principal)
- [ ] Jakov Petrina (Sartura; build system)
- [ ] Pavo Banicevic (Sartura)
- [ ] Kishore Atreya (Marvell PLM)
- [x] Steve Noble (amazon; DENT TSC lead)
- [ ] Sandeep Nagaraja (amazon; lead engineer)
- [x] Vincent Tong (amazon)
- [ ] Carl Roth (Amazon)
- [ ] Taskin Ucpinar (Amazon)
- [ ] Sridhar Rao (LF)
- [x] Dean Lee 

# Agenda

- new features requests:

    - debian 9 is EOL 
        - debian 10 progress
        - https://github.com/taraschornyiplv/dentOS/tree/buster

    - .1x with RADIUS
        - need to check with Sartura about it 
        - what about test cases???

       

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
      - OS support ?
      - New platform with exente SDI for swved in ONIE
    - New build system
        - onl base system is complex 
        - repitable builds
        - flexible configuration 
        - support for custom kernel
        - support for platform 
        - support for smaller image size(current size 500M)
        - current buils is broken due to apt.opennetlinux.org
            - we have a backup in OCP server
        
        ODM can write PCLP dribers but not kernel drivers(for now)
            - need to get commitment from them(ODM) to support    

        - we need to have ONLP
        possible candidates:
            - replica
                - need to check if we can have onlp on Replica. yes we can  but never tested it
            - yocto
                - there is onlp port for it (meta-opennetworklinux) 
            - buidroot 
                - need to check if we can have onlp in Buildroot

    - MRP (Media redundancy protocol)

    TC persistance from Amazon
        - Got ok from legal
        - Carl to work on this,  Vincent to provie timeline 






-   Vendor switchdev features support for C-release

    - Support for BR_LOCKED flag offload (dataplane support from Marvell planned)
        - do we need to backport kernel support for 5.15?
            - it is better to stay with 5.15. 
            - if there is someone to backport it we are ok.
    - IGMP snooping  (dataplane support from Marvell planned)
    - Static IPv6 routing (offloading support from Marvell planned)

- 802.1x

    - SARTURA update:
            - Documentation released for Replica platform in next few weks
            - Implementation for replica only
                - based on hostapd. Vlan approached is used
            - Sartuta will take a look if they will integrate it to dentOS
                - to be integrated after Replica is done  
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
- [x] Get updates from Sartura about .1x implementation 
- [ ] Need to get info from Marvell/Nvidia about IPv6 features supported
- [ ] Need to fix an APT problem(current build is broken).