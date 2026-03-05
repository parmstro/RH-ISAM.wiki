## Welcome to the Red Hat Infrastructure Standard Adoption Model


This is the new home of the documentation for the Red Hat Infrastructure Standard Adoption Model (RHISAM) documentation.
To start out, the Red Hat Infrastructure Standard (RHIS) addresses the implementation and technical architecture, and the Red Hat Infrastructure Standard Adoption Model (RHISAM) is the logical architecture and methodology.
Think of it as "The What" and "The How". 
The documentation of "The How" is in the [rhis-builder wiki](https://github.com/parmstro/rhis-builder/wiki).
<br>
<br>

----

<br>

#### What is the Red Hat Infrastructure Standard and why would I implement it?

The Red Hat Infrastructure Standard is an opinionated model for running Red Hat Enterprise Linux workloads, utilizing all its features and integrated with Red Hat Management tooling, at scale in a hybrid multi-cloud. 
Aging and end-of-life operating system platforms present serious operational and security challenges to IT organizations. 
RHIS is used to modernise IT workload deployments without disrupting critical business while adopting recommended practices.
RHIS uses automation and infrastructure as code to deliver these composable standard operating environment workflows delivering workload instances and virtual machines using gitOps methodology.

This workload-centric approach allows IT organizations to do the following:
- Adopt Red Hat recommended practices and workflows.
- Run workloads on Red Hat Enterprise Linux at scale in a hybrid multi-cloud environment.
- Simplify cloud migrations and re-deployments
- Modernization of existing workloads by upgrading major releases in-place and converting workloads to RHEL.
- Reduce technical debt, operationalise security and compliance, automate delivery, patching and maintenance.

<br>

> 
> ### "Automating a snowflake simply creates a very expensive snowflake and a bunch of brittle code."
>
> ##### \- Anonymous Platform Architect
>

<br>

Linux adoption is no different than any other operating system. 
It starts with 1 person deploying 1 server and figuring out how it is supposed to work. 
Then create a second system and connect the systems on a network. 
Now figure out all the things that make systems talk and play nice with each other on a network.
Authentication, Name Services, Time Services, etc.. all the things that are there before we even think about putting an application on a system.
Then we have to keep it up to date as we work with it, back it up, configure it. 
All this is pretty simple with 2 machines and not very labour intensive. 
What happens when we get to 10? 100? 1000?

![StandardiseAutomateIterate](https://github.com/parmstro/RH-ISAM/wiki/images/RHIS_Standardize.png)

Each team can take their own approach to these challenges.
Then when they come together, we get standards that, well, aren’t so standard anymore.
Standardisation requires refactoring.
When refactoring, we need to ensure composability. 
Standardisation and composability delivers the requirements for Automation.

"**This** is the way we deliver on *X*"

It's not done, because it's never perfect. Perfect is the enemy of Good.

We Iterate. We Layer. We Accelerate

-----
**Prev: **

**Next: [Standard Operating Environments](https://github.com/parmstro/RH-ISAM/wiki/2%E2%80%90Standard%E2%80%90Operating%E2%80%90Environment)**