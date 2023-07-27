# WCP-3: Synchronization

## Description
WCP-3, Synchronization, involves merging two or more parallel branches into a single subsequent branch. This pattern ensures that the execution threads of these parallel branches come together at a specific point in the process. Typically, these branches are created using the Parallel Split construct earlier in the process model. The synchronization point waits for all incoming branches to complete before passing control to the task immediately following it. This coordination prevents data inconsistencies and allows for a harmonized progression of the workflow.

## Petri-Net Representation


[insert image]

***



## PASS Representation


### PASS Variation 1: Parallel Split Across 2 Subjects with Message Exchange 


[insert image]




### PASS Variation 2: Parallel Split with Concurrent Processes: Initiating Parallel Activities



[insert image]


### PASS Variation 3: Pseudo Parallel Split with Choice Segment and subsequent Synchronization (WCP-3)

[insert image]


## Discussion




***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 27, 2023, from https://www.workflowpatterns.com