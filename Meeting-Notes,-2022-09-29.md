
DENT Roadmap and Feature Working Group

===
  

2022 September 29

# Attendees

- [x] Taras Chornyi (PLVision)
- [ ] Mickey Rachamim (Marvell)
- [ ] Jon Polom (Department of Defense; research engineer)
- [ ] Robert Marko (Sartura; kernel devel)
- [ ] Luka Perkov (Sartura; principal)
- [ ] Jakov Petrina (Sartura; build system)
- [ ] Pavo Banicevic (Sartura)
- [ ] Kishore Atreya (Marvell PLM)
- [x] Steve Noble (Amazon; DENT TSC lead)
- [ ] Sandeep Nagaraja (amazon; lead engineer)
- [x] Vincent Tong (amazon)
- [ ] Carl Roth (Amazon)
- [x] Taskin Ucpinar (Amazon)
- [ ] Sridhar Rao (LF)
- [ ] Dean Lee (Keysight)
- [ ] Elad Nachman (Marvell)
- [ ] Liao Lawrence (Delta)

# Agenda


1) Release date for DENTv3- EOY (preliminary)
    - have OK from Sartura
    - have OK from Amazon
    - have OK from Marvell

2) Get info from Marvell regarding QoS: will be available till EOY


- C-Release feature status

    
         - Network Access Control: 802.1x 
            - 802.1x authenticator and userspace tools 
            - 802.1x 

                status: we have an owner (Sartura). 
                test cases: in Q4

        - TC persistence

            - status: owner Amazon (Carl Roth)

         - STP/RSTP (per vlan stp state)

            - Status: owner: NA

         - IGMP Snooping 

            - Status: owner: NA (marvell driver will support is)

         - IPv6 parity with IPv4 

            - Status: owner: NA (Static IPv6 routing offloading support from Marvell planned))

        - Port Security 

            - Status: owner: NA

        - QoS mapping 

             - Status: owner: NA(Marvell Prestera Switchdev driver will support QoS as part of the DENT 3.0 release.)

        - wireguard application 

             - Status: owner: NA

        - Port Isolation 
        
            - Status: owner: NA (The Prestera driver in the dentOS kernel has port isolation support. This is a global setting per bridge, not per VLAN. Ability to develop and offload private VLAN would be challenging. Port Isolation does not appear to have any support in mlxsw for Spectrum.)

        -   Documentation for Network features supported for DENT 2.0
            - Port config 
            - L2 features(bridge,vlan) 
            - Frr
            - Link aggregation

            - where? what level
    
        - Build system change
            - Until dent as a project decides to move to any build system Onl based buils are "official" dentOS
            - Marvell plans to release switchdev driver(Linux 5.15) features till end of the year

        - Dent community will 



https://github.com/bisdn/meta-open-network-linux (still supported)

Build system slides - done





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




  

# Actions

- [ ] Need to develop specifications for 802.1x driver portion
- [ ] Amazon will provide source for TC persistence tool for review by working group members
- [x] Get updates from Sartura about .1x implementation 
- [ ] Need to get info from Marvell/Nvidia about IPv6 features supported
- [ ] Need to fix an APT problem(current build is broken).
- [x] Amazon to check if they can work on build system update