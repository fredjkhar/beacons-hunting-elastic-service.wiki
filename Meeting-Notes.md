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

### Beaconning
Comment from client
- Keep looking for different datasets

# 2024-03-18
### Beaconning POC
- Very impressed with the direction this proof of concept / early development is looking.
- System may be able to be used not only for beaconning but also calculating the score for other stages of the ransomware
- Try to find a beaconning specific dataset, but if not available, it may be possible to simulate beaconning using virtual machines, anything reaching out to an IP somewhere
- Look at aggressive beaconning to hone in the solution then less aggressive to refine the solution.

### Lateral Movement
- Some lateral movement may be benign, and will need to ensure that it’s malicious lateral movement and not normal activity.
- May be a good idea to corroborate with stages of ransomware near the lateral movement stage.
- Start applying this in a POC

### Virtual Machine Testing Environment
- There may be other options instead of real malware to simulate data and test our solutions.
- Look into non malicious Cobalt Strikes


