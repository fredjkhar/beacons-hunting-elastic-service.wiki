# Week 6 - ELK Stack and beyond

## Documentation of planned architecture:

Sysmon with WinlogBeats: Collects logs on system actvity - this can be used to log data on internet traffic so that we can analyze what traffic goes where and why. Sysmon is also capable of monitoring other related processes so if anything suspicious is going on at the same time as some suspect internet traffic, we have a bit more reason to inspect where that internet traffic is going and to block it/otherwise handle it. WinlogBeats is a tool that allows us to send this collected log data to Logstash (or ElasticSearch directly, if we so choose).

Logstash: This will be used to pipe data from Sysmon/WinlogBeats to ElasticSearch. Logstash also allows for a variety of data transformations, allowing us to take the raw log data and transform it into easily-parsed data entries, before sending it to ElasticSearch for storage and later analysis.  

ElasticSearch: A NoSQL real-time database that is very flexible and capable of storing many different kinds of data and allowing for dynamic queries. 

Kibana + ElastAlert: Using Kibana alongside ElastAlert. Kibana offers many of the same tools that Jupyter Notebooks does - graphs, histograms, and other useful data visualizations. It also offers built-in integration to ElasticSearch, interactivity with the visualized data, and pre-built filters/aggregation. ElastAlert is a framework for generating alerts from any sort of anomaly from collected data in ElasticSearch. Of course, that means it’s well-suited to alerting us to the use of malware beacons from the collected log data. 

Jupyter Notebooks (will probably not use): Alternatively, we can use Jupyter Notebooks in place of Kibana and/or ElastAlert. Using Jupyter we can create queries in Python on the data stored in ElasticSearch to analyze and also visualise the data. This will be immensely helpful since we could easily see and identify patterns within internet traffic to specific addresses - e.g. if there is some traffic to a specific address that we don’t understand what it’s used for that occurs more or less every hour, that could be a malware beacon that needs to be handled.

![image](https://github.com/fredjkhar/SEG491X-T64-Capstone/assets/45071113/1d4fb057-5596-40a8-9007-06b2eb7df2a4)


## Beacon Score Calculation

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





## Why Use Docker
###  What is Docker
Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. By taking advantage of Docker's methodologies for shipping, testing, and deploying code, you can significantly reduce the delay between writing code and running it in production.

Simply put, Docker allows you to ship, test, and deploy your applications in any environment without worrying about incompatible issues regardless of the machine’s configuration settings. Thus, no less work when developing applications coupled with a standardized way to deploy them.

Docker streamlines the development lifecycle by allowing developers to work in standardized environments using local containers which provide your applications and services. Containers are great for continuous integration and continuous delivery (CI/CD) workflows.

Consider the following example scenario:
Your developers write code locally and share their work with their colleagues using Docker containers.
They use Docker to push their applications into a test environment and run automated and manual tests.
When developers find bugs, they can fix them in the development environment and redeploy them to the test environment for testing and validation.
When testing is complete, getting the fix to the customer is as simple as pushing the updated image to the production environment.

https://docs.docker.com/get-started/overview/
[What Is Docker and Why Should You Use It [Containers 101] - Sematext](https://sematext.com/glossary/docker/#:~:text=Docker%20is%20popular%20because%20it,was%20used%20to%20write%20Docker%3F)

###  Docker vs Bare Metal
Containers virtualize just the operating system, instead of virtualizing the entire physical machine like VMs.
Difference between running on bare metal and in a container is less than 1% (0.8%). Containers share the hosts resources better than a virtual machine is able to.
[Elasticsearch on Docker Tutorial | Elastic Docker Containers Configuration - Sematext](https://www.youtube.com/watch?v=TpiHgWqW4Yw&ab_channel=Sematext)
https://medium.com/techmormo/what-is-virtualization-bare-metal-vs-virtual-machines-vs-containers-f3d8be22ad34
Docker Advantages
Here are some of the main benefits that you’d get from implementing Docker:

Cost-saving: Docker containers use far less memory, especially when compared to their counterparts (virtual machines). Thus, you spend less on IT infrastructure resources.
Flexible resource sharing: Your containerized apps are all running on the same operating system even though your application and its dependencies are isolated from the underlying operating system and other containers by Docker containers.
Multi-Cloud Platforms: Almost all of the main cloud service providers support running Docker, and switching between environments is simple. Thus, you can ship anytime and anywhere.
Configuration and consistent delivery of your applications: Docker offers a faster, more resource-efficient, and standardized way to develop, ship, and run applications. Applications can be distributed on various platforms without worrying about framework, library, and compatibility issues.
Pipelines: Docker allows you to standardize the development and release cycle. This acts as a form of legacy change management for applications and encourages Continuous Integration and Continuous Delivery (CI/CD). Thus, building agile and scalable applications is possible.
Containers can run anywhere agnostically
Consistent environment and scalable
Easy to manage
Container orchestration to automate the maintenance process.


##  Setting Up ELK With Docker
###  Download
Download docker if not already installed

Download and unzip the following
https://github.com/deviantony/docker-elk
###  Installation
Open a command prompt and cd to the downloaded folder
Run docker-compose up
###  Configuration
Configuration setting are found in the docker-compose.yml and .env files
##  Kibana Features
https://www.elastic.co/guide/en/fleet/8.12/fleet-overview.html
###  Fleets
https://www.elastic.co/guide/en/kibana/current/fleet.html

###  Agents
Elastic Agent is a single, unified way to add monitoring for logs, metrics, and other types of data to a host. It can also protect hosts from security threats, query data from operating systems, forward data from remote services or hardware, and more. A single agent makes it easier and faster to deploy monitoring across your infrastructure. Each agent has a single policy you can update to add integrations for new data sources, security protections, and more.

As the following diagram illustrates, Elastic Agent can monitor the host where it’s deployed, and it can collect and forward data from remote services and hardware where direct deployment is not possible.
https://www.elastic.co/guide/en/fleet/current/fleet-overview.html
https://www.elastic.co/elastic-agent
###  Alerts
Alerting enables you to define rules, which detect complex conditions within different Kibana apps and trigger actions when those conditions are met. Alerting is integrated with Observability, Security, Maps and Machine Learning. It can be centrally managed from Stack Management and provides a set of built-in connectors and rules for you to use.

Alerting works by running checks on a schedule to detect conditions defined by a rule. When a condition is met, the rule tracks it as an alert and responds by triggering one or more actions. Actions typically involve interaction with Kibana services or third party integrations. Connectors enable actions to talk to these services and integrations. This section describes all of these elements and how they operate together.
https://www.elastic.co/guide/en/kibana/current/kibana-alerts.html
https://www.elastic.co/guide/en/kibana/current/alerting-getting-started.html
###  Integrations
Elastic integrations provide an easy way to connect Elastic to external services and systems, and quickly get insights or take action. They can collect new sources of data, and they often ship with out-of-the-box assets like dashboards, visualizations, and pipelines to extract structured fields out of logs and events. This makes it easier to get insights within seconds. Integrations are available for popular services and platforms like Nginx or AWS, as well as many generic input types like log files.

Kibana provides a web-based UI to add and manage integrations. You can browse a unified view of available integrations that shows both Elastic Agent and Beats integrations.

https://www.elastic.co/guide/en/integrations-developer/current/what-is-an-integration.html
https://www.elastic.co/integrations

## Windows Integration
### What Does Windows Integration Do?
Collect logs and metrics from Windows OS and services with Elastic Agent.
The Windows integration allows you to monitor the Windows OS, services, applications, and more.

Use the Windows integration to collect metrics and logs from your machine. Then visualize that data in Kibana, create alerts to notify you if something goes wrong, and reference data when troubleshooting an issue.

For example, if you wanted to know if a Windows service unexpectedly stops running, you could install the Windows integration to send service metrics to Elastic. Then, you could view real-time changes to service status in Kibana's [Metrics Windows] Services dashboard.

https://docs.elastic.co/en/integrations/windows
### How To Use It With Sysmon
Logs help you keep a record of events that happen on your machine. Log data streams collected by the Windows integration include forwarded events, PowerShell events, and Sysmon events. Log collection for the Security, Application, and System event logs is handled by the System integration. See more details in the Logs reference.

## Elastic Security-Labs
https://www.elastic.co/security-labs

https://www.elastic.co/security-labs/hunting-for-lateral-movement-using-event-query-language
https://www.elastic.co/security-labs/identifying-beaconing-malware-using-elastic
https://www.elastic.co/security-labs/detect-credential-access