DENT Roadmap and Feature Working Group
===

*Date ---* 2021 June 17
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [ ] Andrew Dunn (Department of Defense; research engineer)
 - [x] Robert Marko (Sartura; kernel devel)
 - [x] Luka Perkov (Sartura; principal)
 - [x] Jakov Petrina (Sartura; build system)
 - [x] Victor Tkachenko (NAG; lead engineer/product manager)
 - [ ] Kishore Atreya (Marvell PLM)
 - [x] Taras Chornyi (PL Vision; switchdev developer)
 - [x] Steve Noble (amazon; DENT TSC lead)
 - [ ] Sandeep Nagaraja (amazon; lead engineer)
 - [ ] Michael Lane (amazon; principle TPM)
 - [ ] Trishan de Lanerolle (Linux Foundation;TPM/Community lead for DENT)
 - [ ] Celement Chang (Delta; BSP developer)
 - [x] Mingxi Kao (Alpha Networks)
 - [ ] Richard Herwig (Whole Foods; bare metal switching)
 - [x] Lawrence Liao (Delta)
 - [ ] Manodipto Ghose (Testing Working Group)
 - [ ] Mike Ward (Accton)
 - [x] Moti Nisim
 - [ ] Mickey Rachamim
 - [x] Robert Perry


# Agenda

 - Review feature board
     - [802.1x discussion](https://jira.dent.dev/browse/DRB-42?focusedCommentId=10041&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-10041)
     - RADIUS/TACACS+
     - NAT64, 66 and PT
     - Keyed IPv6 tunnel
 - Feature background stories and research are critical to defining how features are implemented
     - Illustrate the concept
     - "User stories"
     - Needs a defined new feature process (in charter)
 - System management features
     - System reset
     - A/B partition
         - two OS installs, update one and boot with fallback
         - inspired by desire to update from one NOS to another NOS
         - probably an edge case not a priority for support?
     - Configuration
         - persistence across full image upgrades
         - Sartura has basic configuration persistence system written for replica (not open source yet)
     - System update
         - Paradigms: full image updater and/or package based
         - Sartura replica has built in whole image system updater, not dependent on ONIE
 - Mininmum set of driver feature requirements
     - develop minimum list of features that switchdev drivers should have in order to provide proper experience with dentOS on a switch
     - switchdev is a way for kernel to offload forwarding of packets to hardware (switch ASIC)
     - Bring to the TSC for a decision whether to develop separate list of driver feature requirements

# Actions

 - [ ] Delta to provide POE controller software specification
 - [ ] Amazon to supply PoE daemon requirements (Steve Noble)
 - [ ] Need to develop specification for 802.1x driver portion
 - [ ] Update build system evaluation rubric with update and deployment process support criteria
     - [ ] image based
     - [ ] package based
 - [ ] Develop vendor agnostic driver feature requirements list
