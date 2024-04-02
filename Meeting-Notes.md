# 2024-03-11
### Logs leading up to beaconning
Comment from client
- Look at earlier logs would be helpful to possibly identify the ransomware earlier
- Look into download cradle
- Try to send logs from unique endpoint to elastic

### Elastalert
Comment from client
- Start small
- Look into detecting one event you know
- Then two events within a specific time frame

### Beaconing
Comment from client
- Keep looking for different datasets

# 2024-03-18
### Beaconing POC
- Very impressed with the direction this proof of concept / early development is looking.
- System may be able to be used not only for beaconing but also calculating the score for other stages of the ransomware
- Try to find a beaconing specific dataset, but if not available, it may be possible to simulate beaconing using virtual machines, anything reaching out to an IP somewhere
- Look at aggressive beaconing to hone in the solution then less aggressive to refine the solution.

### Lateral Movement
- Some lateral movement may be benign, and will need to ensure that it’s malicious lateral movement and not normal activity.
- May be a good idea to corroborate with stages of ransomware near the lateral movement stage.
- Start applying this in a POC

### Virtual Machine Testing Environment
- There may be other options instead of real malware to simulate data and test our solutions.
- Look into non malicious Cobalt Strikes


# 2024-04-01

### Virtual Machine ELK integration
Got winlogbeat installed and configured on a windows virtual machine to send event/sysmon logs to the ELK container on the host machine
Comments from client
- Look into what advantages logstash could provide instead of just running beat

### Sysmon Config File
used to parse simply the data we need to gather from Sysmon and remove the information we don't need
Comments from client
- Good job
- Make sure it is complementary and not redundant to the work being done by winlogbeat

### Havoc C2 Environment
Comments from client
- Keep working on it, it may take a while with many headaches
- Client available for help / consultation if really stuck
- prog Garzon has worked with this technologie before and may have some resources

### Creation of mock beaconing data
- If files are being blocked by windows, try password protecting zipping them, that way windows wont be able to scan them
- Setup NAT in virtual machine to ensure different machines have different IP's
- When trying to get the data from ELK, use the ELK python libraries and API