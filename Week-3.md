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