DENT Roadmap and Feature Working Group
===

*Date ---* 2021 October 13
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [ ] Andrew Dunn (Department of Defense; research engineer)
 - [x] Robert Marko (Sartura; kernel devel)
 - [ ] Luka Perkov (Sartura; principal)
 - [x] Jakov Petrina (Sartura; build system)
 - [ ] Victor Tkachenko (NAG; lead engineer/product manager)
 - [ ] Kishore Atreya (Marvell PLM)
 - [x] Taras Chornyi (PL Vision; switchdev developer)
 - [x] Steve Noble (amazon; DENT TSC lead)
 - [ ] Sandeep Nagaraja (amazon; lead engineer)
 - [ ] Michael Lane (amazon; principle TPM)
 - [ ] Trishan de Lanerolle (Linux Foundation;TPMCommunity lead for DENT)
 - [ ] Celement Chang (Delta; BSP developer)
 - [ ] Mingxi Kao (Alpha Networks)
 - [ ] Richard Herwig (Whole Foods; bare metal switching)
 - [ ] Lawrence Liao (Delta)
 - [ ] Manodipto Ghose (Testing Working Group)
 - [ ] Mike Ward (Accton)
 - [ ] Moti Nisim (Marvell)
 - [ ] Mickey Rachamim (Marvell)
 - [ ] Robert Perry
 - [ ] Naresh Kumar
 - [ ] Krishnamurthy Mayya
 - [ ] Moni Levy (nvidia)
 - [ ] Jan Lubbe
 - [x] Carl Roth


# Agenda

 - New topics
    - scrub B-release feature issue list for future releases
        - Reviewed driver supported features for B-release milestone items
        - Closed, moved or updated items for B-release
        - Need to discuss telemetry at next TSC call
    - scrub C-release feature issue list
    - project goals discussion
        - what is main objective of DENT project?
        - how best can we enable the user to accomplish their goals/desires with "products" of the DENT project/community?
    - what should be in the dentOS released images?
        - min set of packages
    - identify features that need a decision point
        - wireguard (strong interest/use potential in this)
        - telemetry
    - "ONLP rewrite to use kernel subsystems"
        - is this the best path to invest in?
        - Setup follow-up meeting to discuss userspace platform management tools (IE: what ONLP does now)
        - Take a high level look at what makes sense across wired switches, wireless APs, and any other device types the DENT project may want to support
        - Steve Noble thinks ONLP shim is possible and best option at least in short term
        - Sartura doesn't like obtrusiveness and complexity of ONLP and suggests examination of what is _minimally_ required to expose enough functionality for end users to develop exactly what they need
        - Mellanox does not use ONLP on Spectrum platforms
        - Participants: nvidia, Sartura, amazon, ODMs [Delta, Accton, WNC]

# Actions

 - [ ] ~~Delta to provide PoE controller software specification~~
 - [ ] Amazon to supply PoE daemon specifications for external contributors (Carl Roth)
 - [ ] Need to develop specification for 802.1x driver portion
 - [ ] Develop vendor agnostic driver feature requirements list
 - [x] Marvell will update Prestera Switchdev wiki with current features (in process)
 - [ ] Create github issue in dentOS repo for platform support model discussion
 - [ ] ~~Setup follow-on platform configuration and support meeting~~ (duplicate)
 - [x] Setup Marvell driver development process discussion with Kishore and Moti (occurred)
