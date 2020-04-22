# Overview
This is an example service project performed for the benefit of others such as the NECCDC Community.  It requires someone in the community to serve as a customer or liaison.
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
Investigate alternatives to the current scoring engine.  This would involve:
* Gather requirements from the NECCDC community to include coaches, team captains (red, black, blue and white) for a scoring engine
* Prioritize those requirements
* Investigate existing scoring engines and Network Management/SLA products for their ability to meet or exceed the requirements to include the current scoring engine.
* Perform a "bake-off" with the three products scoring highest on requirements compliance and customizability
* select a product
* Integrate unsupported, but high priority requirements
* Test the selected product at NECCDC 2021 Qualification round