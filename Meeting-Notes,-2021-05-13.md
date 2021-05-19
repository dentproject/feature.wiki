DENT Roadmap and Feature Working Group
===

*Date ---* 2021 May 13
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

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


# Agenda

 - Reminder about new meeting day/time on Thursdays at 10:00 ET / 07:00 PT
 - Discuss Kanban board: https://jira.dent.dev/secure/RapidBoard.jspa?rapidView=2&selectedIssue=DRB-9
 - Feature acceptance criteria and process
 - Identify if any features slated for C-release can be pulled ahead to fill in gaps in next release created by removing gNMI, netconf and YANG from B-release
 - Reminder about Upstream Working Group kickoff on Monday, 10 May at 10:00 ET / 7:00 PT


## POE high level
 - Software is split into three components typically:
     - CLI/Management interface
     - Southbound interface interacting with MCU/firmware (poke the firmware to make configuration changes)
     - MCU firmware, responsible for interacting with the hardware itself (typically proprietary)


## 802.1x
 - Moved to "B Release"
 - Marvell will develop low level driver support
 - Sartura will develop userspace component

## Feature development process thoughts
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
