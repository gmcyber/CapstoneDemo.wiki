# Overview
## The Problem
The NECCDC competition has used a scoring engine for the last several years that while functional, has several limitations including:
* Scalability Issues
* Lack of On the fly addition of checks
* All or nothing architecture.  If a worker for a single environment fails to check in, the entire check is halted
* Overly complex framework and check configuration options
* Work arounds to add internal LAN checks are overly complex and require a worker in each team environment
* No agent functionality
* Team Views are not customizable; We don't necessarily want a team to be distracted by the performance of their competitors

## The Topic