# WCP-2: Parallel Split

## Description
WCP-2, also known as "Parallel Split," is a basic control flow pattern that represents the divergence of a branch into two or more parallel branches, each of which executes concurrently. This pattern allows a single thread of execution to be split into multiple branches, enabling tasks to be executed simultaneously. The branches may or may not be re-synchronized at some future time¹.

## Petri-Net Representation

[insert image](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-2/wiki/WCP-2_PetriNet.png?raw=true)

***



(Source: http://www.workflowpatterns.com/patterns/control/basic/wcp1.php)

## PASS Representation
In PASS, the Parallel Split always involves at least two subjects, as per the convention in the Subject Behavior Diagram (SBD) where all decisions are modeled as Exclusive Or decisions. With only one subject, it would be possible to achieve a parallel-like behavior using a Choice Segment, but this is considered a Pseudo Parallel Split, which will be further explained in [Variation 3](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3).

In PASS, we can generally distinguish between three variations of the Parallel Split: [Parallel Split Across 2  Subjects with Message Exchange](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-1-parallel-split-across-2-subjects-with-message-exchange), [Parallel Split with Concurrent Processes: Initiating Parallel Activities](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-2-parallel-split-with-concurrent-processes-initiating-parallel-activities), and [Pseudo Parallel Split with Choice Segment and subsequent Synchronization (WCP-3)](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3).

### PASS Variation 1: Parallel Split Across 2 Subjects with Message Exchange 


<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-2/wiki/WCP-2_Variation1_Overview.png?raw=true" alt="WCP-2_Variation1_Overview" width="800">


This image showcases the "Parallel Split with Message Exchange", a process modeled in PASS involving two subjects engaged in a message exchange. In this scenario, Subject 2 sends a message to Subject 1, leading to a parallel split in the process. After receiving the message, Subject 1 starts its own activities simultaneously with Subject 2's ongoing tasks. This process demonstrates the concurrent execution of activities between the two subjects, enabled by the message exchange and the parallel split pattern.

### PASS Variation 2: Parallel Split with Concurrent Processes: Initiating Parallel Activities



<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-2/wiki/WCP-2_Variation2_Overview.png?raw=true" alt="WCP-2_Variation2_Overview" width="1000">

In this model, three subjects are involved, and the Parallel Split is initiated by Subject 1. Subject 1 has two Send States in succession, sending messages to the other two subjects in sequence. Upon receiving the messages, Subject 2 and Subject 3 start their processes concurrently. The activities of Subject 2 and Subject 3 run in parallel.

### PASS Variation 3: Pseudo Parallel Split with Choice Segment and subsequent Synchronization (WCP-3)

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-2/wiki/WCP-2_Variation3_Overview.png?raw=true" alt="WCP-2_Variation3_Overview" width="800">

In the model depicted above you can see another model in PASS involving only one subject. The Parallel Split is achieved through the ChoiceSegment. However, it is considered a Pseudo Parallel Split because the execution is not parallel. Nevertheless, for the sake of completeness, we include it. Additionally, this model combines two workflow control patterns, including [WCP-3](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%903:-Synchronization) through the subsequent synchronization.
## Discussion

WCP-2 is widely utilized and also applied within PASS. However, caution should be exercised when using the Choice Segment to achieve the Parallel Split, as it's execution is not parallel, as depicted in [Variation 3](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3).



***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 14, 2023, from https://www.workflowpatterns.com