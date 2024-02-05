# Elasticsearch (ELK)
## Elasticsearch and ELK Description
**Elasticsearch:** It's a NoSQL JSON-based data store, designed for storing, searching, and analyzing large volumes of data in real-time. It provides a powerful search engine capable of handling complex queries across various types of data.

**Kibana:** This is the visualization layer of the ELK Stack. It offers a web-based UI for configuring Elasticsearch indices, exploring data, and creating dashboards with various widgets and visualizations like charts, graphs, and maps.

**Logstash:** Logstash is a server-side data processing pipeline that ingests data from multiple sources, transforms it according to specified configurations, and then sends it to a "stash" like Elasticsearch or other destinations. It's highly extensible and can handle various types of data inputs, transformations, and outputs.

**Beats:** Beats are lightweight data shippers that send various types of operational data to Elasticsearch or Logstash for analysis. There are different types of Beats available, each specialized for collecting different kinds of data, such as Filebeat for log files, Metricbeat for system and application metrics, Packetbeat for network traffic, etc.

Together, Elasticsearch, Logstash, Kibana, and Beats form the ELK Stack, which is a powerful toolset for centralized logging, monitoring, and analytics. It's widely used in various applications, including log analysis, performance monitoring, security analytics, and more.


- [Introduction to ELK Stack (YouTube)](https://youtu.be/ZP0NmfyfsoM)
- [Elastic YouTube Channel](https://www.youtube.com/watch?v=dRV4MshJCNw&ab_channel=Elastic)
- [Event Logs and ELK Tutorial (YouTube)](https://www.youtube.com/watch?v=n9mE5MXGkaA&ab_channel=Sematext)

## Event Logs and ELK
- Windows	1100	The event logging service has shut down
- Windows	1102	The audit log was cleared
- 4698, 4699, 4700, 4701, 4702 Events related to Windows scheduled tasks being created, modified, deleted, enabled or disabled
- Event ID 7045 shows that the system indicated installed a new service on your server
- 4688: A new process has been created
- Event ID 1074 - this event is logged in two situations: either by a shutdown command from the Start menu or when an application causes the computer to restart or shutdown.

- [Windows Server Security Events List](https://www.xplg.com/windows-server-security-events-list/)
- [Elastic YouTube Channel](https://www.youtube.com/watch?v=dRV4MshJCNw&ab_channel=Elastic)
- [Winlogbeat Documentation](https://www.elastic.co/beats/winlogbeat)
- [Windows Event Log IDs Reference (PDF)](https://sansorg.egnyte.com/dl/qytumKxH0y)

# ELK Stack with Winlogbeat and YARA

### Project Overview
The goal is to develop a robust system for detecting malware activities, specifically focusing on C2 communications and persistence mechanisms. This will be achieved by:

* Collecting Windows logs using Winlogbeat.
* Storing and indexing logs in Elasticsearch.
* Visualizing and analyzing data with Kibana.
* Integrating YARA rules to filter and identify specific log patterns related to malware.
* Training an ML model to detect anomalies and patterns indicative of malware activity that might not be caught by YARA rules alone.

### Components

- **Elasticsearch**: Serves as the central repository for indexing and searching Windows log data.
- **Kibana**: Offers visualization and dashboard capabilities to analyze data and monitor system alerts.
- **Winlogbeat**: Responsible for collecting and forwarding Windows logs to Elasticsearch.
- **YARA**: Employs tailored rules to scan logs for specific malware signatures and patterns, flagging entries for further investigation.
- **ML Model**: Detect data anomalies and patterns that may signify malware activities, complementing static rule-based detection.

### Workflow

1. **Data Collection**: Deployment of Winlogbeat on Windows hosts to forward collected log data to Elasticsearch for indexing.
2. **Data Analysis**: Utilization of Kibana for real-time data visualization, enabling security analysts to monitor system behavior and conduct incident investigations.
3. **YARA Integration**: Application of selected YARA rules to log data to identify known malware signatures and tactics, either pre- or post-indexing in Elasticsearch.
4. **ML Model**: Training of an ML model on historical log data aimed at detecting patterns and anomalies indicative of malware, with continuous analysis of incoming data for potential threats.
5. **Alerting and Response**: (Initial/Test configuration) Configuration of Kibana alerts to notify security teams about potential malware detections from YARA rules or ML models, facilitating prompt investigative and responsive actions.

### ML Datasets
1. **[Empire Userland Registry Run Keys](https://securitydatasets.com/notebooks/atomic/windows/persistence/SDWIN-190319023812.html#)**: This dataset represents adversaries modifying local Run registry keys (i.e. HKLM:SOFTWARE\Microsoft\Windows\CurrentVersion\Run) for persistence. It also captures the execution of the persistence mechanism.
2. **[Empire Userland Scheduled Tasks](https://securitydatasets.com/notebooks/atomic/windows/persistence/SDWIN-190319024742.html#)**: This dataset represents adversaries creating and/or executing local scheduled tasks to maintain persistence in an environment.
3. **[Remote Scheduled Task Creation](https://securitydatasets.com/notebooks/atomic/windows/persistence/SDWIN-201219070027.html)**: This dataset represents a threat actor creating a scheduled task remotely using schtasks.
4. **[Remote Scheduled Task Modification](https://securitydatasets.com/notebooks/atomic/windows/persistence/SDWIN-201219075059.html#)**: This dataset represents a threat actor modifying a scheduled task remotely.

### Other datasets

https://securitydatasets.com/notebooks/atomic/windows/persistence/intro.html

![image](https://github.com/fredjkhar/SEG491X-T64-Capstone/assets/105554676/e674e4f5-5e79-40ca-8c6e-76539236c1b0)

## Anomaly Detection Algorithms
Implement algorithms suitable for anomaly detection:
- **Isolation Forest**: Efficient for high-dimensional datasets.
- **One-Class SVM**: Effective for novelty detection.
- **Autoencoders**: Neural network-based approach that identifies anomalies by reconstruction errors.

## Model Training
Split the dataset into training and testing sets. Train the anomaly detection model using the training set.

## Model Evaluation
Evaluate the model using AUC-ROC and precision-recall metrics to assess performance.

## Deployment
Deploy the trained model to process new logs, either in real-time or batch mode.

## Monitoring and Updating
Regularly monitor model performance and update the training dataset with new log types and identified anomalies to refine the model.

## Output
The model outputs a score representing the likelihood of a log entry being an anomaly. Define a threshold to classify entries as normal or malicious based on acceptable false positive and negative rates.


