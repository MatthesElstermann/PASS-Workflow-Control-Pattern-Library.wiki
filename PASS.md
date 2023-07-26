# Parallel Activity Specification Schema (PASS)

The Parallel Activity Specification Schema (PASS) is a modeling language and framework designed to represent and analyze complex business processes. PASS provides a subject-oriented approach to process modeling, focusing on the interactions and collaborations between different subjects or actors involved in a process.

## Introduction

In the field of business process management, PASS offers a powerful tool for modeling, analyzing, and orchestrating business processes. It allows for the representation of complex process behaviors, including parallel activities, decision points, synchronization, and resource allocation.

## Subject-Oriented Modeling

PASS employs a subject-oriented modeling paradigm, where subjects represent the actors or participants involved in a process. By modeling processes from a subject-oriented perspective, PASS enables a more intuitive and natural representation of complex processes. This approach facilitates a better understanding of the interactions and dependencies between subjects.

## Two Levels of Modeling

PASS utilizes two levels of modeling to capture the intricacies of business processes:

### Subject Interaction Diagram (SID)

The Subject Interaction Diagram (SID) provides an overview of the collaboration and interactions between subjects in a process. It visualizes the flow of messages and the exchange of information between subjects, highlighting the coordination and dependencies between actors. The SID offers a high-level perspective of the process, capturing the relationships and communication patterns between subjects.

### Subject Behavior Diagram (SBD)

The Subject Behavior Diagram (SBD) focuses on the behavior and activities of individual subjects. It provides a detailed view of each subject's activities, decisions, and interactions within the process. The SBD captures the sequential, parallel, and conditional behavior of subjects, allowing for a granular representation of their activities and responsibilities. It's important to note that every subject from the Subject Interaction Diagram (SID) has a corresponding Subject Behavior Diagram (SBD), except for Interface subjects.

By combining the SID and SBD, PASS enables a comprehensive representation of complex business processes, considering both the collaboration between subjects and the behavior of individual actors.

## Components

PASS comprises several core components that define the structure and behavior of a process. These components include:

### Subjects 
The image showcases different types of subjects in the PASS modeling language: Subject, Multi-Subject, Interface Subject, and Interface Multi-Subject. These subjects represent actors or participants involved in a business process

   <img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/7827d06f-378b-4658-901a-d09f5d106478" alt="PASS_Components_Subjects" style="max-width: 60%; height: auto;" />


* **Subject**: Represents an individual actor or participant in the process. Each subject has its own set of activities, resources, and data.
* **Multi-Subject**: Represents multiple instances of a subject with the same role or type.
* **Interface Subject**: Interface Subjects function in the SID the same way as normal Subjects do, but they don't have a Subject Behavior Diagram (SBD). This is because the SBD might be described elsewhere, not relevant for analysis, or too complex.
* **Interface Multi-Subject**: Interface Multi-Subjects function in the SID the same way as normal Multi-Subjects do, but they don't have a Subject Behavior Diagram (SBD). This is because the SBD might be described elsewhere, not relevant for analysis, or too complex.

The use of different subject types in the PASS modeling language provides flexibility and enables the representation of complex process scenarios involving various actors and their interactions


### Messages
Enable communication and exchange of information between subjects.

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/fafdeca6-1d31-4b15-a2c8-9d05678a54d7" alt="PASS_Components_Messages" style="max-width: 30%; height: auto;" />

In the provided example image of the SID, we can see Subject A and Subject B, representing two subjects involved in a process. The diagram showcases Subject A sending Subject B a message labeled "Message".

### States & Transitions

In Subject Behavior Diagrams (SBDs), so-called states and transitions play a crucial role when modeling the behavior and activities of individual subjects. Unlike the Subject Interaction Diagram (SID), which focuses on the interaction between subjects, the SBDs provide a detailed view of how the corresponding subject behaves within a process.


<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/ace38f3d-64c3-428a-845c-e074ae08a58e" alt="PASS_Components_States_Transitions" style="max-width: 60%; height: auto;" />

### States
There are three types of states that can be observed in SBDs: Do States, Send States, and Receive States. Do States are represented by yellow boxes and indicate the activities or tasks that a subject performs internally or on their own. These states capture the specific actions or operations carried out by the subject within the process without external interaction. Send States, depicted usally with green boxes, represent the points where a subject initiates the sending of a message to another subject. Receive States, here shown as red boxes, represent the points where a subject expects to receive a message from another subject.

### Transitions
Transitions in SBDs connect different states and represent the flow of the process. On them defined are the conditions or criteria that must be satisfied for a subject to transition from one state to another. Transitions can be categorized into three types: D Transitions, Send Transitions, and Receive Transitions.

* Do Transitions: These transitions connect a Do State to an other State and define the conditions that need to be met for a subject to move from one activity to another within its internal behavior. Usually described is a (conditional) result or outcome of a Do-State that is necessary to travers a given transition. In simple cases with only one outgoing transition this might be a simple "done". In other cases it may be a more complex description to differentiate on condition from the condition of another Do-Transition originating from the same stae.

* Send Transitions: These transitions connect a Send State to an other State and represent the conditions that must be fulfilled for a subject to transtion to the next state. Usually that menas to send a specific message to another subject. Note that Send States should have only one outgoing Send Transition. 

* Receive Transitions: These transitions link Receive State to an other State and specify the conditions that need to be satisfied for a subject to transtion to the next state. For Receive States this means to being able to receive a specific message from another subject. With multiple outoing Receive Transtions from a Receive State one can be choosen arbitrarily if both Message could be received during execution. 

By utilizing states and transitions, the SBDs provide a comprehensive representation of how subjects interact, execute activities, and exchange information within the process.


For more detailed information, examples, and advanced topics related to PASS, please refer to the additional resources and references provided in the sidebar.

