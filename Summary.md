## How each member contributed
| Member Name | Work Contributed |
| --- | --- |
| Noah Thompson | Research + ELK + Winlogbeat Configuration |
| Fredj  | Research + Beaconing algorithms + Sysmon + Metasploitable C2 |
| Tisham | Research + ElastAlert + Havoc C2 |
| Adnane | Research + ELK + VirtualBox + Havoc C2 |
| Sergio | Research + ELK + Sysmon Configuration |

Note: work on ElastAlert was temporarily shelved due to it being less relevant compared to other parts of the project, also we decided to use the Metasploit framework instead of Havoc C2 due to some issues we weren't able to resolve with the Havoc C2 configuration.

## Summary of issues you have had to consider and resolve
- Event Noise -> resolved using Sysmon events and only capturing event needed for our solution
- Get everyone up and running with the ELK stack -> use a docker container to simplify the process
- Ingest data relevant data to ELK -> Winlogbeat allows us to sent the relevant sysmon events from virtual Windows machine

## Estimated time spent by each team member. Create a table and put individual contributions and time spent.
| Name | Total Time | Contributions |
| --- | --- | --- | 
| Noah Thompson | 70 | Research = 30 hrs, ELK container = 20 hrs, Kibana setup = 5 hrs, Winlogbeat = 10 hrs, JupyterNotebook algorithm = 5 hrs |
| Fredj  | 85 | Research = 35 hrs, Beaconing algorithms = 25, Sysmon config = 5h, Metasploitable C2 = 10 hrs |
| Tisham | 65 | Research = 30 hrs, ElastAlert = 25 hrs, Havoc C2 = 10 hrs|
| Adnane | 58 | Research = 36 hrs, ELK setup = 13 hrs, Ubuntu & VirtualBox = 2 hrs, Havoc C2 = 7 hrs |
| Sergio | 63 | Research = 25 hrs, ELK Beaconing Lab Setup = 15 hrs, Kibana Setup = 3 hrs, Sysmon Configuration XML = 20 hrs|

## A list of all documents produced in the Wiki (with links).
[Home](https://github.com/fredjkhar/SEG491X-T64-Capstone/wiki)

[Meeting Notes](https://github.com/fredjkhar/SEG491X-T64-Capstone/wiki/Meeting-Notes)

[Summary](https://github.com/fredjkhar/SEG491X-T64-Capstone/wiki/Summary)

[Week 1 - Initial Solutions Proposal](https://github.com/fredjkhar/SEG491X-T64-Capstone/wiki/Week-1-%E2%80%90-Initial-Solutions-Proposal)

[Week 3 - ELK Stack with ML](https://github.com/fredjkhar/SEG491X-T64-Capstone/wiki/Week-3-%E2%80%90-ELK-stack-with-ML)

[Week 6 - ELK Stack and beyond](https://github.com/fredjkhar/SEG491X-T64-Capstone/wiki/Week-6-%E2%80%90-ELK-Stack-and-beyond)

[Week 8 - Progress update](https://github.com/fredjkhar/SEG491X-T64-Capstone/wiki/Week-8-%E2%80%90-Progress-update)

## Have you achieved what you planned for the first semester?
We were able to achieve a solid foundation for ingesting relevant Sysmon logs into ELK from multiple sources.
We are able to use that information to run our detection in JupyterNotebook.
We were able to create a proper Sysmon configuration in order to filter important processes for beaconing detection and concentrated on Event ID 3 events.
We were able to learn about Network Security to find a proper solution for our project. 


## What is your plan for the second semester (one paragraph)
- Continue working on beaconing detection
- Create easy to use visual representation for our data
- Continue research on detection using other steps of ransomware, and include extra detection layers if possible