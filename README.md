# HomeLab
This repo is for my homelab project for improving my practical cybersecurity skills. This is a personal homelab for building and documenting SOC skills including SIEM setup with Wazuh, log analysis, detection engineering and network monitoring. I will use Wazuh, Proxmox, PiHole and networking concepts for this.

Overview
This project is to simulate a SOC environment using a SIEM to collect data from endpoints and create alerts which are mapped to frameworks like MITRE ATT&CK. The plan is to get these alerts automatically triaged as a end goal. The goal behind this project is to improve my practical SOC analyst skills to improve my skills for a career in cybersecurity

Architecture
Hypervisor: Proxmox VE 9.2 using a HP ProDesk 400 G5 Mini with i5-9500T, 16GB RAM and 256GB NVMe
Network: GL.iNET Beryl AX travel router to be used as a private LAN for this project
SIEM: Wazuh running on Ubuntu Server 2404 LTS VM
Endpoints:
            Windows 11 laptop - with Wazuh agent & Sysmon
            Raspberry Pi 500 - 
Frameworks used in this project:
                                  MITRE ATT&CK for techniques
                                  NIST SP 800-61 for handling incidents
                                  CIS Ubuntu 24.04 Benchmark for security posture

Progress so far

  Infrastructure:
      Proxmox VE installed and configured
      Ubuntu Server VM with Wazuh
      Wazuh setup completed

  Endpoints:
      Windows agent setup and reporting to Wazuh
      Sysmon installed and reporting to Wazuh for better alerts
      Raspberry Pi 500 endpoint setup - still needs completed
                        
