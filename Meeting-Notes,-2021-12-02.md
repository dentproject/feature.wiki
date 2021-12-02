DENT Roadmap and Feature Working Group
===

*Date ---* 2021 December 2
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [ ] Andrew Dunn (Department of Defense; research engineer)
 - [ ] Robert Marko (Sartura; kernel devel)
 - [x] Luka Perkov (Sartura; principal)
 - [ ] Jakov Petrina (Sartura; build system)
 - [ ] Victor Tkachenko (NAG; lead engineer/product manager)
 - [ ] Kishore Atreya (Marvell PLM)
 - [x] Taras Chornyi (PL Vision; switchdev developer)
 - [ ] Steve Noble (amazon; DENT TSC lead)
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
 - [x] Mickey Rachamim (Marvell)
 - [ ] Robert Perry
 - [ ] Naresh Kumar
 - [ ] Krishnamurthy Mayya
 - [ ] Moni Levy (nvidia)
 - [ ] Jan Lubbe
 - [ ] Carl Roth
 - [ ] Richard Lee (Accton)


# Agenda
- TSC representatives
  - need to identify a proxy or alternate voting representative
  - Ask Andrew
  - Taras can be fallback
- End-user support models
  - Marvell will coordinate with Accton to identify who+where for end user device support
  - Unsure if Delta will want to join in on these discussions. Not selling to end users.
- 802.1x
  - Sartura starting development on a dot1x authenticator daemon
  - Possibly early preview in January of 2022?
- C-Release feature list
  - Interface configuration management
    - priority should be to provide verified options with documentation:
        - networkd
        - ifupdown2
        - ifupdown-ng
    - Stretch goals with lower priority for preview level feature:
        - gNMI
        - yang, netconf, resconf
  - Configuration persistence across reboot and update
    - ostree
    - doesn't provide actual separate partition
    - does provide for configuration file persistence but not migration
    - A/B partition desirable but hard to manage
    - configuration file migration assistance would be nice but also could be left to users
  - Security
    - 802.1x
      - test trap of 0x888E with `tc filter` rule
      - need examine feasibility and options for building authenticator daemon
    - STP security
      - BPDU guard
      - kernel does not support per-VLAN STP, RSTP only
      - mstpd mimics mSTP due to kernel shortcoming
      - need to propose extending the kernel to address this shortcoming
      - need configuration documentation for `networkd`, `ifupdown2`, `ifupdown-ng`
    - DHCP snooping
      - Need to examine feasibility
      - Try `tc` rules to trap DHCP request and responses
      - Driver could trap this by default
    - Port isolation/private VLAN
    - IGMP snooping
    - Wireguard
  - Offer replica-based "alternate" release flavor
    - Begin moving dentOS to replica for build system
    - Additional community feature release built with replica with in kernel BSP (no ONL) for supported hardware
    - Base platform
      - Debian or Gentoo
      - Perhaps offer both?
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
- [x] Amazon to supply PoE daemon specifications for external contributors (Carl Roth)
- [ ] Need to develop specification for 802.1x driver portion
- [ ] Develop vendor agnostic driver feature requirements list
- [x] Marvell will update Prestera Switchdev wiki with current features (in process)
- [ ] Create github issue in dentOS repo for platform support model discussion
