
DENT Roadmap and Feature Working Group

===
  

2023 June 22

# Attendees

- [x] Taras Chornyi (PLVision)
- [x] Luka Perkov (Sartura; principal)
- [x] Sridhar Rao(LF)
- [x] Jonas Gorski (BISDN)


# Agenda


1) Release date for DENTv3.1 (Jun 22 2023)
2) Systemd tc integration
3) PVST integration 
4) kernel upgrade
5) DHCP Snooping
6) DentOS user guide document
7) Build system migration
8) Debian 10 




# Systemd tc integration
    1) replace petunia with systemd(potential customer request)
        - have a project around this
        - any sponsoring org
            - no sponsoring org. propose to ask for funding

# DHCP snooping
    1) any sponsoring org (potential customer request)
        - no sponsoring org. propose to ask for funding

# DentOS user guide document
    there is no user documentation available for DentOS
     1) any sponsoring org (maybe Amazon ???)

we can use the Marvell wiki as a starting point https://github.com/Marvell-switching/switchdev-prestera/wiki
and use https://github.com/bisdn/bisdn.github.io as a baseline


# Build system migration
1) Yocto (ONL based)
    need a budget allocation 
    limitation:
        - one kernel per image
        - can not have the same kernel module name from different package
2) Replica (upstream-based)
    have support for current dent HW
        - upstream based

3) TBD

# PVST integration 
    extend Marvell driver to support PVST
    use the latest kernel infra to offload it
    - any sponsoring org

# kernel upgrade or at least update
    currently 5.15.11 we need to update to 5.15.latest (118 as of Jul 22)
    - we have https://github.com/dentproject/linux/commits/dent-linux-5.15.105
    - can we move switchdev driver to a separate package

    possibly to upgrade to the latest LTS 6.1
        - any sponsoring org

# Debian 10 

    - porting done
    - test results https://plvisiondevs.github.io/dent-test-results/2023-06-15/result_14_05.html

# TC persistency: 
 - code accepted.
 - Test cases not available yet


# Action items: 
- [ ] Mentors: We need to get them first
- [ ] Systemd TC: a formal request
