# WCP-2: Parallel Split

## Description
WCP-2, also known as "Parallel Split," is a basic control flow pattern that represents the divergence of a branch into two or more parallel branches, each of which executes concurrently. This pattern allows a single thread of execution to be split into multiple branches, enabling tasks to be executed simultaneously. The branches may or may not be re-synchronized at some future time¹.

## Petri-Net Representation

The original WCP-2 is depicted wrong.
[insert image]

***



(Source: http://www.workflowpatterns.com/patterns/control/basic/wcp1.php)

## PASS Representation
In PASS, the Parallel Split always involves at least two subjects, as per the convention in the Subject Behavior Diagram (SBD) where all decisions are modeled as Exclusive Or decisions. With only one subject, it would be possible to achieve a parallel-like behavior using a Choice Segment, but this is considered a Pseudo Parallel Split, which will be further explained in Variation 3.

In PASS, we can generally distinguish between three variations of the Parallel Split: [Parallel Split Across 2  Subjects with Message Exchange](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-1-parallel-split-across-2-subjects-with-message-exchange), [Parallel Split with Concurrent Processes: Initiating Parallel Activities](link), and Pseudo Parallel Split with Choice Segment.

### PASS Variation 1: Parallel Split Across 2 Subjects with Message Exchange 


[insert image]


This image showcases the "Parallel Split with Message Exchange", a process modeled in PASS involving two subjects engaged in a message exchange. In this scenario, Subject 2 sends a message to Subject 1, leading to a parallel split in the process. After receiving the message, Subject 1 starts its own activities simultaneously with Subject 2's ongoing tasks. This process demonstrates the concurrent execution of activities between the two subjects, enabled by the message exchange and the parallel split pattern.

### PASS Variation 2: Parallel Split with Concurrent Processes: Initiating Parallel Activities



[insert image]




## Discussion




[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 14, 2023, from https://www.workflowpatterns.com