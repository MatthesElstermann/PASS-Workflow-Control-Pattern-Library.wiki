# WCP-2: Parallel Split

## Description
WCP-2, also known as "Parallel Split," is a basic control flow pattern that represents the divergence of a branch into two or more parallel branches, each of which executes concurrently. This pattern allows a single thread of execution to be split into multiple branches, enabling tasks to be executed simultaneously. The branches may or may not be re-synchronized at some future time¹.

## Petri-Net Representation

The original WCP-2 is depicted wrong.
[insert image]

***



(Source: http://www.workflowpatterns.com/patterns/control/basic/wcp1.php)

## PASS Representation


### PASS Variation 1: Simple Sequence with one Subject


[insert image]


### PASS Variation 2: Sequence Across Two Subjects with Message Exchange



[insert image]




## Discussion




[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 14, 2023, from https://www.workflowpatterns.com