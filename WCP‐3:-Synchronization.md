# WCP-3: Synchronization

## Description
WCP-3, Synchronization, involves merging two or more parallel branches into a single subsequent branch. This pattern ensures that the execution threads of these parallel branches come together at a specific point in the process. Typically, these branches are created using the Parallel Split construct earlier in the process model. The synchronization point waits for all incoming branches to complete before passing control to the task immediately following it¹. This coordination prevents data inconsistencies and allows for a harmonized progression of the workflow.

## Petri-Net Representation


[insert image]

***



## PASS Representation
In PASS, the Synchronization always involves at least two subjects, as per the convention in the Subject Behavior Diagram (SBD) where all decisions are modeled as Exclusive Or decisions. In cases where there is only one subject, it is possible to achieve a form of Synchronization by employing a prior Parallel Split through a Choice Segment. However, it is important to note that this is considered a Pseudo Parallel Split, as discussed in [WCP-2 Variation 3].(https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3).

In PASS, we can generally distinguish between three variations of the Synchronization: [Synchronization Across 2 Subjects](link), [Synchronization Across 3 Subjects](link), and [Synchronization with one Subject, preceded by a Pseudo Parallel Split through ChoiceSegment](link).

### PASS Variation 1: Synchronization Across 2 Subjects

[insert image]




### PASS Variation 2: Synchronization Across 3 Subjects

[insert image]


### PASS Variation 3: Synchronization with one Subject, preceded by a Pseudo Parallel Split through ChoiceSegment

[insert image]


## Discussion




***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 27, 2023, from https://www.workflowpatterns.com