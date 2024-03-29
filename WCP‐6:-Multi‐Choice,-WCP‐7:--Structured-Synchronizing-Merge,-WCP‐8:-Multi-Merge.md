## Description
By looking closer at each of the patterns, it is clear that they are interconnected. Thats why it is easier to show the patterns together at one Use Case.

### WCP-6: Multi-Choice
The branch diverges into two or more branches. It is similar to [WCP-4: Exclusive Choice](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice) since the decision which branch or branches to proceed on is made at runtime. The difference is that the thread of control can be here passed to multiple branches and in WCP-4 it is only passed to one branch.¹

### WCP-7: Structured Synchronizing Merge
Merging two or more branches from an earlier Multi-Choice construct to a single branch. In order to pass the thread of control to the subsequent branch, all active incoming branches must be enabled.¹

### WCP-8: Multi Merge
Merging two or more branches to a single branch. The difference to WCP-7 is that in this pattern the thread of control goes immediately to the subsequent branch without waiting for the other incoming branches to be enabled.¹

## Petri-Net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/) website


***



## PASS Representation





***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 29, 2024, from https://www.workflowpatterns.com