DENT Roadmap and Feature Working Group
===

*Date ---* 2021 June 24
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [ ] Andrew Dunn (Department of Defense; research engineer)
 - [x] Robert Marko (Sartura; kernel devel)
 - [x] Luka Perkov (Sartura; principal)
 - [x] Jakov Petrina (Sartura; build system)
 - [ ] Victor Tkachenko (NAG; lead engineer/product manager)
 - [ ] Kishore Atreya (Marvell PLM)
 - [x] Taras Chornyi (PL Vision; switchdev developer)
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
 - [x] Moti Nisim
 - [ ] Mickey Rachamim
 - [x] Robert Perry


# Agenda

 - New features
     - ONLP-like hardware support
         - hardware management for front panel LEDs, system cooling, query EEPROM
         - management daemon + CLI to interact with hardware
         - not in kernel
         - Sartura has written kernel driver for TN48M
             - interact with lm-sensors for fan control
             - does fan control provide ability to define fail over criteria and actions?
             - need to follow up with drivers for other Delta platforms, WNC, Edge-core, etc.
         - need to define useful/desirable features from ONLP that are needed in a "replacement"
             - follow up: define "translation" list between used ONLP features for hardware support and equivalent in kernel subsystems
     - Package management
         - Adding binary software to release
             - formats supported?
         - Building component from source
             - should be easy to integrate into build system?
         - Should base image have package manager available?
             - NGL: package stream
             - gentoo: pre-built portage binaries can be built and hosted
         - Paradigm for extended base image with new software
             - packages
             - containers
                 - questionable on low memory systems
                 - 8 GB DDR4 on 1GBase-T platforms currently
             - revised image build with needed software
         - Build system needs to support tailoring images to devices with array of resource capabilities (small to large amounts of memory, storage and processing)
             - define minimum system requirements for "official" image releases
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
