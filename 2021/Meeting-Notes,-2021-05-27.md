DENT Roadmap and Feature Working Group
===

*Date ---* 2021 May 27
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
 - [x] Trishan de Lanerolle (Linux Foundation;TPM/Community lead for DENT)
 - [ ] Celement Chang (Delta; BSP developer)
 - [x] Mingxi Kao (Alpha Networks)
 - [x] Richard Herwig (Whole Foods; bare metal switching)
 - [x] Lawrence Liao (Delta)
 - [x] Manodipto Ghose (Testing Working Group)
 - [x] Mike Ward (Accton)
 - [x] Moti Nsim
 - [x] Mickey Rachamim


# Agenda

 - Pulse check on group charter review
 - Review feature kanban board
 - Discuss release cadence
 - Discuss meeting cadence

# Notes

 - Take 1 more week to review charter
 - 802.1x maybe is not possible to include in B release
     - Release B already closed from driver development standpoint
     - In validation stages
     - Move on to release C?
     - Will check with Kishore on timing/release
 - "Maintenance" release between major feature releases
     - could introduce new driver features
     - bug fixes
     - continuous delivery would be nice, but needs build system improvements to enable
     - TSC needs to initiate review of both replica and Network Grade Linux
 - Release B timing (July 2021)
     - Marvell side on track
     - without 802.1x driver support
     - Sartura has userspace side of 802.1x authenticator completed
 - Release C (end of 2021/beginning 2022)
     - 2 releases per year not unreasonable for Marvell
     - target this release for build system
        - replica or NGL to replace of ONL
        - ONLP (platform support) is the more difficult question
        - Platform support may take longer
 - Meeting frequency
     - Reduce frequency after charter decided and B release features soldified
     - Need to figure out if 802.1x is in B release or not

# Actions

 - [ ] Delta to provide POE controller software specification
 - [ ] Amazon to supply PoE daemon requirements (Steve Noble)
