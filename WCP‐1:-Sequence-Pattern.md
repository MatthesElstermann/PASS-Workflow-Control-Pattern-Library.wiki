# WCP-1: Sequence Pattern
WCP-1, also known as the Sequence Pattern, is one of the fundamental Workflow Control Patterns (WCPs) used in process modeling. This pattern represents a sequential execution of activities, where each activity is performed one after the other in a defined order.

## Description
The Sequence Pattern consists of a series of activities connected in a linear sequence. The output of one activity serves as the input for the subsequent activity, ensuring a sequential flow of execution. This pattern is often used to model processes where activities must be performed in a specific order or when there are dependencies between activities.

## Petri-Net Representation
In a Petri-Net representation, the Sequence Pattern is depicted using a series of interconnected places and transitions. Each place represents the completion of an activity, and the transitions represent the triggers for moving to the next activity. Tokens flow through the places, indicating the progress of the execution.

![image](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-1:%20Sequence/wiki/WCP-1_PetriNet.png?raw=true)

***



(Source: http://www.workflowpatterns.com/patterns/control/basic/wcp1.php)

## PASS Representation
When translating the Sequence Pattern into the Parallel Activity Specification Schema (PASS), the pattern is represented using PASS constructs. In PASS, each activity within the sequence is represented as a State (Do State, Send State, Receive State), and the order of execution is defined using Transitions. In PASS there are two simple ways to represent the Sequence Pattern: [Simple Sequence with one Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%901:-Sequence-Pattern#pass-variation-1-simple-sequence-with-one-subject) and [Sequence Across Two Subjects with Message Exchange](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%901:-Sequence-Pattern#pass-variation-2-sequence-across-two-subjects-with-message-exchange).

### PASS Variation 1: Simple Sequence with one Subject


<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-1:%20Sequence/wiki/WCP-1_Variation1_Overview.png?raw=true" alt="WCP-1_Variation1_Overview" width="800">

This image represents a basic workflow control pattern in PASS, showcasing a simple sequence with one subject. The Subject Interaction Diagram (SID) consists of a single subject, representing an actor or participant involved in the process.

In the Subject Behavior Diagram (SBD), there is a sequential flow of activities represented by three consecutive Do States. The naming convention used in the Petri net model has been incorporated into the model.

This pattern demonstrates a straightforward sequential execution of activities within a single subject, providing a clear representation of the process flow.

### PASS Variation 2: Sequence Across Two Subjects with Message Exchange



<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-1:%20Sequence/wiki/WCP-1_Variation2_Overview.png?raw=true" alt= "WCP-1_Variation2_Overview" width="700">


This variation consists of two subjects connected by a sequential flow. The sequence starts in Subject 1 and continues to Subject 2 through a Send and a Receive State.

The Subject Behavior Diagrams (SBD's) illustrates the sequential execution of activities in both subjects.
This variation demonstrates a simple sequential flow of activities between two subjects. It showcases how messages are exchanged between subjects to control the process flow and ensure activities are performed in the correct order



## Discussion
The WCP-1 Sequence Pattern provides a simple yet powerful way to model sequential activities within a process. By using this pattern, you can effectively represent and manage the order of execution, enabling precise control over the flow of activities.





