DENT Roadmap and Feature Working Group
===

*Date ---* 2021 September 30
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [x] Andrew Dunn (Department of Defense; research engineer)
 - [x] Robert Marko (Sartura; kernel devel)
 - [ ] Luka Perkov (Sartura; principal)
 - [x] Jakov Petrina (Sartura; build system)
 - [ ] Victor Tkachenko (NAG; lead engineer/product manager)
 - [x] Kishore Atreya (Marvell PLM)
 - [x] Taras Chornyi (PL Vision; switchdev developer)
 - [x] Steve Noble (amazon; DENT TSC lead)
 - [ ] Sandeep Nagaraja (amazon; lead engineer)
 - [ ] Michael Lane (amazon; principle TPM)
 - [x] Trishan de Lanerolle (Linux Foundation;TM/Community lead for DENT)
 - [ ] Celement Chang (Delta; BSP developer)
 - [ ] Mingxi Kao (Alpha Networks)
 - [ ] Richard Herwig (Whole Foods; bare metal switching)
 - [x] Lawrence Liao (Delta)
 - [ ] Manodipto Ghose (Testing Working Group)
 - [ ] Mike Ward (Accton)
 - [ ] Moti Nisim (Marvell)
 - [x] Mickey Rachamim (Marvell)
 - [ ] Robert Perry
 - [ ] Naresh Kumar
 - [ ] Krishnamurthy Mayya
 - [ ] Moni Levy (nvidia)
 - [ ] Jan Lubbe


# Agenda

 - New topics
    - "ONLP rewrite to use kernel subsystems"
        - is this the best path to invest in?
        - Setup follow-up meeting to discuss userspace platform management tools (IE: what ONLP does now)
        - Take a high level look at what makes sense across wired switches, wireless APs, and any other device types the DENT project may want to support
        - Steve Noble thinks ONLP shim is possible and best option at least in short term
        - Sartura doesn't like obtrusiveness and complexity of ONLP and suggests examination of what is _minimally_ required to expose enough functionality for end users to develop exactly what they need
        - Mellanox does not use ONLP on Spectrum platforms
        - Participants: nvidia, Sartura, amazon, ODMs [Delta, Accton, WNC]
    - Upstream focus as feature
        - kernel upstream board support packages from ODMs instead of ONLP
        - need to determine viability and how DENT project could/should support ODMs in achieving this
        - possibly double edged sword?
        - how to handle non-public platforms
            - custom developed platforms
            - proprietary to ODM
            - etc
        - Marvell wants to continue to use DENT project to inform their driver development
            - Per Mickey, everything will be upstreamed in time
            - Driver is to be developed as a general switchdev driver available in kernel for any OS to use
            - Long term goal aligns well with 
     - Marvell release documentation needs improvement
         - [wiki](https://github.com/Marvell-switching/switchdev-prestera/wiki) update is in process
         - List of features will be added to [README](https://github.com/Marvell-switching/switchdev-prestera/blob/main/README.md) when full support is in mainline
         - Mickey will respond with current B release features to email with Trishan and Steve
         - Still need to determine how this will be handled in subsequent releases. Features are currently mentioned in pull request merge messages:
             - [dentOS fork branch v3.0.1](https://github.com/Marvell-switching/dentOS/tree/v3.0.1)
             - [switchdev-prestera](https://github.com/Marvell-switching/switchdev-prestera)
             - This needs to be aggregated and maintained somewhere more discoverable.
             - To discuss at next TSC meeting.
     - How to interact with Marvell driver development team?
         - Use github issues [here](https://github.com/Marvell-switching/switchdev-prestera/issues) for driver specific issue coordination
         - Kishore suggests to create issues and go over in weekly meetings to increase engagement
         - Mickey suggests discussing new features in Feature Working Group first
         - Need to update dent.dev website with current planned features
         - Kishore insists on having a "roadmap" of features covering next 2-3 releases mostly as a marketing tool to attract customers. This list should be informed using the [dentOS milestones](https://github.com/dentproject/dentOS/milestones). Mickey thinks project may be too immature for proper roadmap.
         - Need to follow process in [draft feature working group charter](https://github.com/dentproject/feature/blob/master/charter.md) and create feature request issue in dentOS repo. Follow with working group discussions.
     - Build system options and replacement: can we get a replica based build flavor going?
         - Impediments?
         - Licensing and ownership should not be blockers to this technical work
         - Can be done in parallel with development of ONL flavor if Sartura is agreeable

# Actions

 - [ ] ~~Delta to provide PoE controller software specification~~
 - [ ] Amazon to supply PoE daemon specifications for external contributors (Carl Roth)
 - [ ] Need to develop specification for 802.1x driver portion
 - [ ] Develop vendor agnostic driver feature requirements list
 - [x] Marvell will update Prestera Switchdev wiki with current features (in process)
 - [ ] Create github issue in dentOS repo for support model discussion
 - [ ] Setup follow-on platform configuration and support meeting
 - [x] Setup Marvell driver development process discussion with Kishore and Moti (occurred)
