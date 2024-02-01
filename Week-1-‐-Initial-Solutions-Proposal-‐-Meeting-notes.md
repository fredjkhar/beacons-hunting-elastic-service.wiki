

# Week 1 - Initial Solutions Proposal

## Solution 1: Auto-start / Scheduler Execution Monitoring

### Project Title
Auto-start / Scheduler Execution Monitoring

### Project Description
Develop a monitoring system targeting unauthorized changes in system settings that allow programs to automatically execute during system boot or user logon.

### Project Scope
- Monitoring Windows Registry, Startup Directories, Scheduled Tasks, and System Services.
- Covering both Windows and Linux operating systems.
- Implementing anomaly detection, change detection, and log analysis.

### Additional Information
- **Registry Monitoring:** Track and alert on unauthorized changes in Windows Registry keys that control autostart programs (Run and RunOnce Registry Keys).
- **Startup Directory Surveillance:** Monitor directories used for autostart programs for any unexpected changes or new file introductions:
  - `C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`
  - `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp`
- **Scheduled Task and Service Monitoring:** Observe for new tasks or modifications in existing scheduled tasks and system services. Example: `schtasks /create /tn “mysc” /tr C:\Users\Public\test.exe /sc ONLOGON /ru “System”`
- **Log Analysis and Anomaly Detection:** Analyze system and application logs for events that indicate modifications in autostart settings and use anomaly detection to identify unusual activities.

### References
- [Persistence in Cybersecurity](https://www.huntress.com/defenders-handbooks/persistence-in-cybersecurity)
- [The Art of Persistence](https://www.cynet.com/attack-techniques-hands-on/the-art-of-persistence/)
- [MITRE ATT&CK Techniques](https://attack.mitre.org/techniques/T1547/)

### Data Sources
- Windows registry, security logs

---

## Solution 2: Duplicate File Detection Using Hashing Algorithms

### Proposed Solution
Duplicate file detection using hashing algorithms to establish redundancy.

### Resources
- [Malware Detection by CrowdStrike](https://www.crowdstrike.com/cybersecurity-101/malware/malware-detection/)
- [Cyclic Redundancy Check by NordVPN](https://nordvpn.com/cybersecurity/glossary/cyclic-redundancy-check/)
- [Compare Two Files Using Hashing in Python](https://www.geeksforgeeks.org/compare-two-files-using-hashing-in-python/)

### Additional Information
Malware often duplicates itself for many reasons, such as to run whenever more files are accessed or to establish redundancy by being in several places on the same device, making it harder to remove completely.

#### Initial Features
- Small scale file duplication detection (within a single folder), using a hashing algorithm.
- Pop up / warning when a file is duplicated.

---

## Solution 3: System Log Analysis for Privilege Escalation Detection

### Proposed Solution
Giving a summary of suspicious admin activity, using info from the Windows Event Viewer.

### Data Sources
- Windows Event Viewer

### Additional Information
Detect when a new user is created on the system or admin-level commands are used and report to the user.

---

## Solution 4: Cybersecurity System for Detection of Backdoor Threats

### Proposed Solution
Implement a Cybersecurity system for detection of backdoor threats using network traffic monitoring.

### Additional Information
Using an existing Network Sniffer Tool like Wireshark to capture network traffic. Potential drawback of requiring lots of data and/or configuration to be fully effective.

### References
- [Detecting and Remediating Command and Control Attacks](https://techcommunity.microsoft.com/t5/microsoft-defender-for-endpoint/detecting-and-remediating-command-and-control-attacks-at-the/ba-p/3650607)
- [Backdoor Attack from Bitsight](https://www.bitsight.com/blog/backdoor-attack)
- [Network Traffic Analysis by VMware](https://www.vmware.com/topics/glossary/content/network-traffic-analysis.html)

---

## Solution 5: Monitor and Restrict RDP Access

### Proposed Solution
Monitor and restrict RDP access to computers in a network, e.g., 2FA or more stringent security measures.

### References
- [Protect RDP Access from Ransomware Attacks by Malwarebytes](https://www.malwarebytes.com/blog/news/2022/03/protect-rdp-access-ransomware-attacks)
- [Top 10 Measures for Detection by BSI](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Cyber-Sicherheitslage/Analysen-und-Prognosen/Ransomware-Angriffe/Top-10-Massnahmen-Detektion/top-10-massnahmen-detektion_node.html)

---

## Solution 6: Application Whitelisting

### Microsoft AppLocker
Built-in feature in Windows that enables administrators to specify which applications and files are allowed to run based on various criteria such as file path, publisher, or file hash.

### Carbon Black Protection (Cb Protection)
Application control and whitelisting solution that provides granular control and visibility into application behaviors.

---

## Solution 7: Network Segmentation

### Overview
Dividing large networks into smaller sub-networks to adapt security controls with greater precision.

### Tools
- **VLAN:** Logical segmentation of a physical network.
- **SDN:** Enables dynamic and programmable network segmentation.
- **Firewalls:** Next-generation firewalls offer advanced features for enforcing network segmentation policies.

### Pertinent Links
- [Network Segmentation by NordLayer](https://nordlayer.com/learn/network-security/network-segmentation/)
- [Intro to VLANs by UI](https://help.ui.com/hc/en-us/articles/222183968-Intro-to-Networking-Introduction-to-Virtual-LANs-VLANs-and-Tagging)

---

## Solution 8: Endpoint Security

### Symantec Endpoint Protection (SEP)
Includes application control features to allow or block applications based on various attributes.

### Pertinent Links
- [Endpoint Security by SentinelOne](https://www.sentinelone.com/cybersecurity-101/endpoint-security/)

---

## How to Safely Contain Malware in a VM

1. **Set Up a Virtual Machine:** Use a virtualization platform to create a VM with a clean OS.
2. **Isolate the VM:** Ensure complete isolation from the production network.
3. **Snapshot the VM:** Take a snapshot or clone before running the malware.
4. **Disable Shared Folders and Clipboard:** Prevent accidental file transfer.
5. **Install Analysis Tools:** Tools like Wireshark, Process Explorer, etc., should be installed.
6. **Use a Sandboxing Environment:** Tools like Cuckoo Sandbox provide an isolated environment for analysis.
7. **Enable VM Monitoring:** Capture system behavior during malware execution.
8. **Limit Resources:** Adjust CPU, memory, and network settings.
9. **Run the Malware:** Execute within the VM and monitor its behavior.
10. **Capture Artifacts:** Capture any artifacts generated by the malware.
11. **Record Observations:** Document findings during analysis.
12. **Analyze Results:** Use data collected to understand malware's impact.
13. **Report and Share Findings:** Consider sharing significant findings with security communities.
14. **Destroy the VM:** Ensure malware containment by reverting or destroying the VM.

### Links
- [Virtual Machine for Malware Analysis](https://www.geeksforgeeks.org/virtual-machine-for-malware-analysis/)
