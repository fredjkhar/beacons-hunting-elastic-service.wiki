# Meeting Notes
**September 2024**


**September 10, 2024: Kickoff Meeting**

Discussion:

Assigned roles for team members (frontend, backend, documentation, testing).
Decided on tools and frameworks, including Vue.js, Django, Docker, and ElasticSearch.
Planned weekly internal meetings for Tuesdays, with client meetings starting later.

Decisions:
Research on project tools to be completed by the next meeting.

Action Items:
Set up the repository.
Begin configuring local development environments.


**September 22, 2024: Preparation for First Client Meeting**

Discussion:
Progress on repository setup.
Drafted system architecture and initial wireframes.
Discussed potential CI/CD workflows using GitHub Actions.
Challenges:
Some members faced challenges setting up development environments.
Action Items:
Finalize wireframes for client presentation.
Address local setup issues.

**September 24, 2024**

Discussion:

Presented:
QA Discussion Identify key areas for testing. Identify key areas for testing. Testing of ELK not common Connectivity testing could be useful Detection model should be tested Plan to test the visual representation once it is implemented. Conduct research on testing
ELK and Deployment Need more implementation of Logstash to increase efficiency Begin planning for deployment, as multiple components require individual setups.
Detection Model Refinements Focus on refining jitter detection Implement whitelisting for selected programs

Get a demo going
Client Feedback:
Include data visualization for beacon analysis.
Focus on modularity in backend services.
Ensure scalability in the design.
Decisions:
Weekly client meetings scheduled for Tuesdays.
Adjust project roadmap based on client feedback.
Action Items:
Begin researching D3.js for data visualization.
Refine backend architecture to improve modularity.

**October 2024**

**October 1, 2024: Backend API Setup**

Discussion:
Worked on backend API structure and routes using Django.
Discussed integration with ElasticSearch for log management.
Planned QA tasks and initial testing strategies.
Challenges:
Debugging API communication with the frontend.
Action Items:
Draft backend test cases.
Finalize API endpoints and improve connectivity with Vue.js.
Present the next steps to client : https://docs.google.com/document/d/1z7p-4poWZyNDiDqnQQkhQlXbU1hT8aj9QzNKQAKCIY0/edit. 
Sharing Ideas and how long it would take us to do it (ex. Research a particular topic, QA, detection medel improvement, UI, etc.). 


**October 7, 2024: QA Planning (Internal Meeting)**

Discussion:
Finalized plans for testing.
Explored automation tools for frontend and backend testing.
Challenges:
Debugging early frontend-backend integration issues.
Action Items:
Develop test cases for backend and frontend components.
Prepare updates for the next client meeting.
Use of Kanban Board.

**October 14, 2024**

 Built and pushed an initial vue application and currently working on displaying the information from the results csv sheet.
 Created github actions to automatically build and push containers to dockerhub on PR merge. Set up a cloud vm that runs elastic and kibana 
 containers. It’s pulling images from docker hub but we still need to manually update the vm in case there is a change to dockerfiles.

 



**October 22, 2024**

Discussion:
Plan Moving Forward: QA Team: Some team members are focusing on QA. WAG testing and unit testing for the Vue front end and detection model. Front-End Team: Developing the front end using Vue, as it is familiar to some team members. Focusing on displaying the output from the detection model in a clean, user-friendly manner. Detection Model Team: Refactoring the current code by splitting it into functions for easier testing. Implementing improvements, including a whitelist for programs.

QA Discussion: Client mentioned that QA is not a top priority. Areas covered in QA: WAG testing. Code coverage. Unit testing.

Next Steps: May schedule two meetings next week to review the QA process. The regular meeting plus a supplemental one, not all members must be present, a one on one meeting can work.



**October 29, 2024: Progress Update**

Discussion:
Focused on updating the client on progress.
Backend cloud hosting discussed but delayed due to technical issues.
Dockerization for both frontend and backend in progress.
Action Items:
Finalize Docker workflows for deployment.

**November 2024**

**November 5, 2024: Team Check-In**

Discussion:
Internal team meeting; no client meeting this week.
Discussed task assignments:
Documentation and backend testing picked up by members.
Frontend automation testing and SonarQube setup still in progress.
GitHub Actions workflows reviewed for frontend testing.
Challenges:
Issues using act for local testing of GitHub workflows.
Action Items:
Finalize pending tasks for the next client meeting.

**November 12, 2024**

Discussion:
Reviewed backend progress:
Resolved VPN and Google Cloud setup issues with client’s guidance.
Logs now accessible through the backend API.
Discussed ElasticSearch integration.
Challenges:
Docker container communication issues persisted.
Action Items:
Refine ElasticSearch integration.
Address API path mismatches for container-to-container communication.

**November 19, 2024: Progress Update**

Discussion:
Reviewed frontend-backend integration progress.
Focused on preparing a functional demo for the December 6 presentation.
Finalized Docker workflows and container routing configurations.
Challenges:
Debugging port communication in Docker Compose.
Action Items:
Complete whitelisting functionality for the frontend.
Test the entire system for the next client meeting.

**November 26, 2024: Final Demo Preparation**

Planned Discussion:
Test full system functionality, including:
Frontend-backend communication.
ElasticSearch logs and reporting.
Visualization using D3.js.
Address any remaining bugs or inconsistencies.
Ensure readiness for the December 6 presentation.
Structure and Notes

**Each meeting focused on:**
Progress Review: Reviewing tasks completed and challenges encountered.
Feedback Incorporation: Addressing client requests and suggestions.
Action Plan: Assigning tasks for the upcoming week.
Internal team check-ins were used to align goals and ensure consistent progress.



Improvements : 

* Huge improvements in the backend, detecting threats, beacons 
* Created github action to automatically run frontend test before pushing and/or merging
* Created dockerfile and docker-compose.yml file to dockerize frontend and push to dockerhub
* Added navigation bar to frontend
* Added test to front end
* Added whitelist page to frontend, created localstorage variable to hold whitelisted data
* Filtered pulled data from api call using whitelisted data
* Currently working on calling the api with a specific date/time range and whitelisted info to only pull desired information from elastic
* implementation of Sonarqube and generate a Token in SonarQube
* Beacon simulation script and testing with VM 
* Script to download sysmon and winlogbeat from powershell 


