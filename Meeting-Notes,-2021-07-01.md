
DENT Roadmap and Feature Working Group
===

*Date ---* 2021 July 1
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [ ] Andrew Dunn (Department of Defense; research engineer)
 - [x] Robert Marko (Sartura; kernel devel)
 - [x] Luka Perkov (Sartura; principal)
 - [x] Jakov Petrina (Sartura; build system)
 - [ ] Victor Tkachenko (NAG; lead engineer/product manager)
 - [ ] Kishore Atreya (Marvell PLM)
 - [ ] Taras Chornyi (PL Vision; switchdev developer)
 - [x] Steve Noble (amazon; DENT TSC lead)
 - [ ] Sandeep Nagaraja (amazon; lead engineer)
 - [ ] Michael Lane (amazon; principle TPM)
 - [ ] Trishan de Lanerolle (Linux Foundation;TPM/Community lead for DENT)
 - [ ] Celement Chang (Delta; BSP developer)
 - [ ] Mingxi Kao (Alpha Networks)
 - [ ] Richard Herwig (Whole Foods; bare metal switching)
 - [ ] Lawrence Liao (Delta)
 - [ ] Manodipto Ghose (Testing Working Group)
 - [ ] Mike Ward (Accton)
 - [x] Moti Nisim (Marvell)
 - [ ] Mickey Rachamim
 - [x] Robert Perry
 - [x] Naresh Kumar
 - [x] Krishnamurthy Mayya


# Agenda

 - New topics
     - Kernel support for 802.1x/EAP? Probably not much benefit.
     - Improve the user experience for configuring 802.1x authenticator
         - Initially proposed solution is "verbose" and perhaps unintuitive, look to derive more elegant solution
     - Targeting DENT 3.0 for Prestera switchdev driver to be able to offload Ether type filtering
         - Current state: `nftables` ether type filtering isn't offloaded right now
     - Maximum MAC addresses per interface not supported in kernel
     - Forwarding database controlled by bridge driver, can't limit MAC addresses
     - Kernel won't see bridged L2 traffic
     - Needs 2 stages of support:
         - kernel bridge driver
         - switchdev interface for ASIC
 - Open items
     - need to define useful/desirable features from ONLP that are needed in a "replacement"
         - follow up: define "translation" list between used ONLP features for hardware support and equivalent in kernel subsystems
     - Package management
         - Adding binary software to release
             - determine what formats are supported
             - determine package manager availability
         - Paradigms for extended base image with new software
             - packages
             - containers
                 - questionable on low memory systems
                 - 8 GB DDR4 on 1GBase-T platforms currently
             - custom image built with needed software
         - Build system needs to support tailoring images to devices with array of resource capabilities (small to large amounts of memory, storage and processing)
             - define minimum system requirements for "official" image releases
     - Feature background stories and research are critical to defining how features are implemented
         - Illustrate the concept with "user stories"
         - Needs a defined new feature process (in charter)
     - System management features
         - System reset
         - A/B partition
             - two OS installs, update one and boot with fallback
             - inspired by desire to update from one NOS to another NOS
             - probably an edge case not a priority for support?
     - Configuration management
         - persistence across full image upgrades
         - Sartura has basic configuration persistence system written for replica
     - System update
         - Paradigms: full image updater and/or package based
         - Sartura replica has built in whole image system updater, not dependent on ONIE
     - Develop minimum list of features that switchdev drivers should have in order to provide proper experience with dentOS on a switch

# Actions

 - [ ] Delta to provide POE controller software specification
 - [ ] Amazon to supply PoE daemon requirements (Steve Noble)
 - [ ] Need to develop specification for 802.1x driver portion
 - [ ] Update build system evaluation rubric with update and deployment process support criteria
     - [ ] image based
     - [ ] package based
 - [ ] Develop vendor agnostic driver feature requirements list
