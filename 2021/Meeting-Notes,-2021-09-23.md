DENT Roadmap and Feature Working Group
===

*Date ---* 2021 September 23
*Zoom meeting  ---* https://zoom.us/meeting/register/tJMod-yvrD4rHtNIpPTosVOj571ECS_lrf8j

# Attendees

 - [x] Jon Polom (Department of Defense; research engineer)
 - [ ] Andrew Dunn (Department of Defense; research engineer)
 - [x] Robert Marko (Sartura; kernel devel)
 - [x] Luka Perkov (Sartura; principal)
 - [x] Jakov Petrina (Sartura; build system)
 - [ ] Victor Tkachenko (NAG; lead engineer/product manager)
 - [x] Kishore Atreya (Marvell PLM)
 - [x] Taras Chornyi (PL Vision; switchdev developer)
 - [x] Steve Noble (amazon; DENT TSC lead)
 - [ ] Sandeep Nagaraja (amazon; lead engineer)
 - [ ] Michael Lane (amazon; principle TPM)
 - [ ] Trishan de Lanerolle (Linux Foundation;TM/Community lead for DENT)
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


# Agenda

 - New topics
    - Review update to dentOS issue tracker with feature request issues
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
        - need to discuss Marvell driver development process
            - does Marvell want to track DENT project or manage development separately?
            - it gets complicated having DENT and Prestera switchdev driver development be very interdependent
            - Kishore agreed to attend but requests to delay until Moti and Mickey can be present
     - Marvell release documentation needs improvement
         - Continue discussion with Moti, Mickey and Kishore about what can be done to improve documentation
         - Look to have version parity between driver release and documentation release
         - Example usage of non-trivial features should be in wiki
         - At a minimum, add a list of supported features to [README](https://github.com/Marvell-switching/switchdev-prestera/blob/main/README.md)
     - How to interact with Marvell driver development team?
         - Use github issues [here](https://github.com/Marvell-switching/switchdev-prestera/issues)??
         - Kishore suggests to create issues and go over in weekly meetings to increase engagement

# Actions

 - [ ] Delta to provide PoE controller software specification
 - [ ] Amazon to supply PoE daemon requirements
 - [ ] Need to develop specification for 802.1x driver portion
 - [ ] Create issue with build system evaluation criteria
 - [ ] Develop vendor agnostic driver feature requirements list
 - [ ] Marvell will update Prestera Switchdev wiki with current features (Moti)
 - [ ] Create github issue in dentOS repo for support model discussion
 - [ ] Setup follow-on platform configuration and support meeting
 - [ ] Setup Marvell driver development process discussion with Kishore and Moti (optional)
