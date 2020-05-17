# The Topic
This project will focus on a bottoms up rapid redesign of CYBER.LOCAL and our class virtualization environment, addressing the above problems.  This will include a rewrite and re-hosting of our [provisioning scripts](https://github.com/gmcyber/openrange) from Powershell to the Ansible Framework.
# Overview
In 2016, CNCS purchased a used Dell Server from eBay, installed vSphere on it and put it on a desk in Foster.  This system was used to run the Fall 2016 SEC350 sections.  Today we have over a dozen hypervisors that have been put in the Champlain Datacenter.

## Topic Description
### CYBER.LOCAL
CYBER.LOCAL is the classroom domain used by students and professors when working in the three labs course virtualization environment.  The following problems represent a few areas for improvement.
* Credentials, CYBER.LOCAL should honor Champlain credentials as opposed to having its own independent set
* IP Address space is limited, we should move from 'C' to 'B' in the Foster Networking lab as well as within the Datacenter network.  This would allow a larger number of hosts within the same collision domain.
* Many cyber.local resources use self signed certificates, this should be fixed prior to the Fall semester
### vSphere
The Course vSphere enviornments are managed through a series of Powershell Classes and Modules that were inherited from Champlain Online, converted to Object Oriented constructs with Powershell 5.  Although the current architecture works well for current course loads, we are not taking advantage of the clustering and load balancing capabilities of vSphere nor do the provisioning modules sufficiently abstract storage and compute. 
* Dynamic load balancing using vSphere clustering and vMotion should be implemented
* Redundant Storage arrays should also be clustered (this depends on a purchase)
* Professors should have the ability to access and modify student VMs. 

# Topic Decomposition
* [[ Next Gen CYBER.LOCAL and vSphere - Decomposition ]]