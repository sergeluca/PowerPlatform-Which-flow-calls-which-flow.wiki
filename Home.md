Welcome to the Power Platform "Which flow calls which flow" utility.

The goal of this utility is to provide a way to figure out which (Microsoft Power Automate) flow is invoked by which flow and which flow calls which flow.
Indeed some applications (like the BPM Toolkit on Github) can have hundreds of Power Automate flows, that call each other.

During the deployment of such solutions, the child flows must be activated before the parent flows.
Also as a developer, it is important to know the impact of modifying an existing flow: which parent flow will be impacted?

So this is what I provide : 
![](https://github.com/sergeluca/PowerPlatform-Which-flow-calls-which-flow/blob/main/Images/flowcallsflow.jpg)






