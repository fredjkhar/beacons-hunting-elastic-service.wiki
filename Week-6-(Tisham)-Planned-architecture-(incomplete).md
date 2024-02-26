### Documentation of planned architecture: 

Sysmon: Collects logs on system actvity - this can be used to log data on internet traffic so that we can analyze what traffic goes where and why. Sysmon is also capable of monitoring other related processes so if anything suspicious is going on at the same time as some suspect internet traffic, we have a bit more reason to inspect where that internet traffic is going and to block it/otherwise handle it.

Logstash: This will be used to pipe data from Sysmon to ElasticSearch. 

ElasticSearch: A NoSQL database that is very flexible and capable of storing many different kinds of data and allowing for dynamic queries.



Jupyter: Using Jupyter Notebooks we can create queries in Python on the data stored in ElasticSearch to analyze and also visualise the data. This will be immensely helpful since we could easily see and identify patterns within internet traffic to specific addresses - e.g. if there is some traffic to a specific address that we don’t understand what it’s used for that occurs more or less every hour, that could be a malware beacon that needs to be handled.

Kibana + ElastAlert: Alternatively, we can use Kibana alongside ElastAlert.

### Explain how a single machine that hosts the ELK stack will ingest the data, store the data, and how it can be indexed and queried with python

Each machine with Sysmon running on it would log the data, pipe it through Logstash into the ElasticSearch database such that we would be able to run queries and visualise/analyse the data.


