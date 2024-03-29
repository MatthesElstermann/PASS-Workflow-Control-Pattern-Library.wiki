## Description
The Exclusive Choice pattern is a branching mechanism where the control flow diverges into multiple paths based on a decision mechanism. Only one path is chosen at runtime, determined by real-time conditions or inputs. This pattern allows for dynamic decision-making, leading to flexible and adaptive process execution¹.

## Petri-Net Representation
To have a look at the petri net representation, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/basic/wcp4.php) website.



## PASS Representation
Pass Exclusive Choice already works with a single subject since when two transitions originate from a state, they are always mutually exclusive. Due to this characteristic of the modeling language, these Exclusive Choice patterns are straightforward to model. 

The following presents three variations to get a better understanding of it: [Exclusive Choice within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice#pass-variation-1-exclusive-choice-within-a-subject), [Exclusive Choice Across 3 Subjects with Message Routing](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice#pass-variation-2-exclusive-choice-across-3-subjects-with-message-routing) and [Exclusive Choice among 3 Subjects Using a Receive State](
https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice#pass-variation-3-exclusive-choice-among-3-subjects-using-a-receive-state).



### PASS Variation 1: Exclusive Choice within a Subject
<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-4/wiki/WCP-4_Variation1_Overview.png?raw=true" alt="WCP-4_Variation1_Overview" width="500">


This is the first variation of WCP-4 and also the simplest, as it consists of a single subject, and the pattern is represented within the behavior of that subject. The subject behavior diagram (SBD) consists only of DO States, and from the first DO State (the Start State) two transitions lead to two different states. Due to the characteristic of the modeling language that these transitions are mutually exclusive, fulfilling the condition of either one determines which Control Flow to follow.


### PASS Variation 2: Exclusive Choice Across 3 Subjects with Message Routing

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-4/wiki/WCP-4_Variation2_Overview.png?raw=true" alt="WCP-4_Variation2_Overview" width="800">


The Exclusive Choice in [Variation 1](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice#pass-variation-1-exclusive-choice-within-a-subject) is fundamentally identical to that in this variation. The dynamic exclusive decision is also made using the DO State (Start State) with two transitions. The difference from Variation 1 is that after the Exclusive Choice, there is a Send State that directs the Control Flow to one of the two subjects that can potentially receive a message. Essentially, it represents the Sequence Pattern across two subjects.



### PASS Variation 3: Exclusive Choice among 3 Subjects Using a Receive State

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-4/wiki/WCP-4_Variation3_Overview.png?raw=true" alt="WCP-4_Variation3_Overview" width="650">


This variation includes two Interface Subjects that send a message to Subject 1. These are modeled as Interface Subjects because their behavior is not crucial for describing the Exclusive Choice Pattern. The Exclusive Choice is achieved through the Receive State, which has two outgoing transitions. Depending on which message is received, the Control Flow follows either one path or the other


***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 27, 2023, from https://www.workflowpatterns.com