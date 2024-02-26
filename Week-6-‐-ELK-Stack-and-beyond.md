# Week 6 - ELK Stack and beyond

## 3. Beacon Score Calculation

### a. Overview
Detect potential Command and Control (C2) communications within network traffic by analyzing patterns of time between network connections. 
It targets identifying malware beacons, which describes how malware on an infected machine periodically communicates back to its controller (a Command and Control, or C2, server) to receive instructions or exfiltrate data, or perform other operations. 

**In networking, beaconing is a term used to describe a continuous cadence of communication between two systems. In the context of malware, beaconing is when malware periodically calls out to the attacker's C2 server to get further instructions on tasks to perform on the victim machine. **

### b. Steps

#### Step 1: Data collection and preprocessing:
* Collect network data focusing on the time, source IP, and destination IP of each network connection.
* Exclude connections involving only private IP addresses.
* For each pair of communicating IPs, sort connection times and calculate differences between consecutive connections.

`network_conn_query = 'Event`
`| where Source == "Microsoft-Windows-Sysmon"`
`| where EventID == 3`
`| where TimeGenerated between (datetime(%s) .. datetime(%s))`
`| extend EvData = parse_xml(EventData)`
`| extend EventDetail = EvData.DataItem.EventData.Data`
`| project-away EventData, EvData`
`| extend NetworkConnectionInitiated = tobool(EventDetail.[7].["#text"])`
`| extend LocalIP = tostring(EventDetail.[9].["#text"])`
`| extend RemoteIP = tostring(EventDetail.[14].["#text"])`
`| where isnotempty(RemoteIP)`
`| where NetworkConnectionInitiated == true`
`| project TimeGenerated, LocalIP, RemoteIP`
`'`

https://github.com/netevert/sentinel-attack/blob/master/parser/Sysmon-OSSEM.txt

#### Step 2: Calculate scores based on timestamps
For each IP pair, calculate:
* **Connection Count Score:** Evaluates the frequency of connections against the observation period. A higher connection count within a shorter period may indicate a more regular and automated communication pattern
* **Skewness (Bowley's Skewness) Score:** Indicates regularity of connection intervals between a pair of communicating IP addresses (closer to 1 suggests a more consistent communication pattern, typical of beaconing).
* **Median Absolute Deviation (MAD) Score:** Reflects dispersion of connection intervals. indicates that the majority of connection intervals are closely clustered around the median interval, making it less influenced by extreme values. (lower values indicate less dispersion).

#### Step 3: Calculate the Coefficient of variation (COV) for NetFlow Analysis
* Introduce an additional layer of analysis by measuring the similarity of NetFlow bytes across communication intervals using the Coefficient of Variation (COV). 
* COV can be used to examine how consistent the sizes of the messages being sent are. If malware is communicating at regular intervals and sending messages of roughly the same size, this could result in a low COV, hinting at potential beaconing activity.

#### Step 4: Periodicity and Jitter Handling
* Refine detection methods to account for regular communication patterns and their variability.
* Autocorrelation: A statistical tool used to measure the relationship between a dataset and a lagged (time-shifted) version of itself over successive time intervals. It helps determine how well the current values of the dataset predict future values.
* Jitter modeling: Jitter introduces variability into the beaconing intervals, which can make periodicity harder to detect with straightforward autocorrelation. Jitter Modeling adjusts for the intentional variability (jitter) in beacon intervals introduced by attackers to evade detection. By modeling this variability, the analysis can still identify underlying periodic patterns.

#### Step 5: Data bucketing for Scalability
Data Bucketing with MapReduce: Segment data by applying the data bucketing process to the network data, organizing it by time intervals. Utilize a MapReduce-like approach to calculate statistics for each bucket independently, then aggregate the results.





