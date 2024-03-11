# WCP-5: Simple Merge



## Description
Simple Merge refers to the convergence of two or more branches into a single subsequent branch. Each activation of an incoming branch leads to the thread of control being passed to the subsequent branch. The Simple Merge pattern allows for the merging of multiple distinct branches without synchronizing them¹.

## Petri-Net Representation


![insert image](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-5/wiki/WCP-5_PetriNet.png?raw=true)

***



## PASS Representation

In PASS, the Simple Merge pattern can be modeled even with just one subject, requiring only two distinct paths converging into a single point(path). In the following, two variations of the pattern are illustrated: [Simple Merge within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%905:-Simple-Merge#pass-variation-1-simple-merge-within-a-subject) and [Simple Merge Across 3 Subjects with Message Routing](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%905:-Simple-Merge#pass-variation-2-simple-merge-across-3-subjects-with-message-routing).



### PASS Variation 1: Simple Merge within a Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-5/wiki/WCP-5_Variation1_Overview.png?raw=true" alt="WCP-5_Variation1_Overview" width="800">

This model showcases the simplest variation of the Simple Merge pattern, involving only one subject. The Simple Merge pattern is implemented in the internal behavior of the subject (in the SBD). Furthermore, it's important to note that this Variation is an XOR-Join, since in PASS SBD's are always Exclusive Choice.

### PASS Variation 2: Simple Merge Across 3 Subjects with Message Routing

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-5/wiki/WCP-5_Variation2_Overview.png?raw=true" alt="WCP-5_Variation2_Overview" width="650">


In this model, three subjects are depicted in the SID. The subjects that send messages to Subject 3 are modeled as Interface Subjects since their internal behavior is not relevant for illustrating the WCP-3. However, it should be clear that these Interface Subjects do have internal behavior as they are responsible for sending the message to Subject 3. In Subject 3, the control flows are then merged through the Receive State (Simple Merge). Unlike [Variation 1](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%905:-Simple-Merge#pass-variation-1-simple-merge-within-a-subject), the Simple Merge in this model is cross-subject, as the original control flows are located within the Interface Subjects. Furthermore it's important to note that this is an Or-Join.


***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 27, 2023, from https://www.workflowpatterns.com