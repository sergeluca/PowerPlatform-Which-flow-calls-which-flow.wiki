Welcome to the PowerPlatform "Which flow calls which flow" project.

The goal of this project is to provide a way to figure out which (Microsoft Power Automate) flow is invoked by which flow and which flow calls which flows.
Indeed some applications (like the BPM Toolkit on Github) can have hundreds of Power Automate flows, that call each other.

During the deployment of such solutions, the child flows must be activated before the parent flows.
Also as a developer, it is important to know the impact of modifying an existing flow: which parent flow will be impacted?

So this is what I provide : 


