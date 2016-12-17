# The first toolkit later know as Swat4WAS
Based on its expertise and knowledge on …
* common WebSphere&reg; Applicaton Server (WAS) administration tasks
* customer needs and pain points
* shell programming
* Java programming
* Eclipse IDE
* Apache Ant

… s&r starts to implement a WebSphere Application Server administration toolkit (Swat4WAS).

The toolkit lets customers define their WAS infrastructure/topology and gives them the ability to automate almost every aspect from setting up a complete cell to adding and updating a new application or resource.
The fact that the toolkit is based on Shell scripts, (Jacl/)Jython and Ant makes it …
* easy to adopt and to extend – even by the customer itself
* easy to integrate into an IDE (e.g. RADAD/Eclipse)
* easy to integrate into a versioning tool (e.g. CVS/SVN/GIT)

# Reasons for Swat4DP
When s&r started with DataPower projects we realized that, compared to WAS administration, there where some parts missing or just different.

We didn't like the deployment approach suggested by IBM because …
* a domain ZIP artifact has the wrong scope
    * compared with WAS it's more like deploying a cluster or even a cell than an application
    * it's not suitable to track changes with common versioning systems
    * it always leads to service disruption
* Deployment Policies do not fit
    * they are not easy to develop/maintain
    * they do not provide general REGEXP support
    * the “path” expressions are not Xpath
    * can't be verified offline
* having a strong WAS background we missed
    * the concept of cells/clusters/servers
    * the central deployment manager
    * rolling updates/deployments
    * environment independent artifacts