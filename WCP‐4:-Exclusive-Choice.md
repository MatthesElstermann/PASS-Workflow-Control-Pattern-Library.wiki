# WCP-4: Exclusive Choice

## Description
The Exclusive Choice pattern is a branching mechanism where the control flow diverges into multiple paths based on a decision mechanism. Only one path is chosen at runtime, determined by real-time conditions or inputs. This pattern allows for dynamic decision-making, leading to flexible and adaptive process execution¹.

## Petri-Net Representation


[insert image]

***



## PASS Representation
Pass Exclusive Choice already works with a single subject since when two transitions originate from a state, they are always mutually exclusive. Due to this characteristic of the modeling language, these Exclusive Choice patterns are straightforward to model. The following presents three variations to get a better understanding of it: [Exclusive Choice within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice#pass-variation-1-exclusive-choice-within-a-subject), [Exclusive Choice Across 3 Subjects with Message Routing](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice#pass-variation-2-exclusive-choice-across-3-subjects-with-message-routing) and [Exclusive Choice among 3 Subjects Using a Receive State](
https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice#pass-variation-3-exclusive-choice-among-3-subjects-using-a-receive-state).



### PASS Variation 1: Exclusive Choice within a Subject
[insert image]




### PASS Variation 2: Exclusive Choice Across 3 Subjects with Message Routing

[insert image]



### PASS Variation 3: Exclusive Choice among 3 Subjects Using a Receive State

[insert image]


## Discussion




***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 27, 2023, from https://www.workflowpatterns.com