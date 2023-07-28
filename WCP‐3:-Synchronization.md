# WCP-3: Synchronization

## Description
WCP-3, Synchronization, involves merging two or more parallel branches into a single subsequent branch. This pattern ensures that the execution threads of these parallel branches come together at a specific point in the process. Typically, these branches are created using the Parallel Split construct earlier in the process model. The synchronization point waits for all incoming branches to complete before passing control to the task immediately following it¹. This coordination prevents data inconsistencies and allows for a harmonized progression of the workflow.

## Petri-Net Representation


[insert image]

***



## PASS Representation
In PASS, the Synchronization always involves at least two subjects, as per the convention in the Subject Behavior Diagram (SBD) where all decisions are modeled as Exclusive Or decisions. In cases where there is only one subject, it is possible to achieve a form of Synchronization by employing a prior Parallel Split through a Choice Segment. However, it is important to note that this is considered a Pseudo Parallel Split, as discussed in [WCP-2 Variation 3](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3).

In PASS, we can generally distinguish between three variations of the Synchronization: [Synchronization Across 2 Subjects](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%903:-Synchronization#pass-variation-1-synchronization-across-2-subjects), [Synchronization Across 3 Subjects](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%903:-Synchronization#pass-variation-2-synchronization-across-3-subjects), and [Synchronization with one Subject, preceded by a Pseudo Parallel Split through ChoiceSegment](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%903:-Synchronization#pass-variation-3-synchronization-with-one-subject-preceded-by-a-pseudo-parallel-split-through-choicesegment).

### PASS Variation 1: Synchronization Across 2 Subjects

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-3/wiki/WCP-3_Variation1_Overview.png?raw=true" alt="WCP-3_Variation1_Overview" width="800">

In the model above, two subjects can be seen with a message exchange from Subject 1 to Subject 2. The synchronization takes place within Subject 2 in this model, as there are initially two Control Flows, one in Subject 1 and the other in Subject 2. These are then synchronized using the Send State and Receive State linkage, so that the synchronization occurs within Subject 2, and the Control Flow continues from there.



### PASS Variation 2: Synchronization Across 3 Subjects

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-3/wiki/WCP-3_Variation2_Overview.png?raw=true" alt="WCP-3_Variation2_Overview" width="600">


***

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-3/wiki/WCP-3_Variation2_Overview_quer.png?raw=true" alt="WCP-3_Variation2_Overview_quer" width="1000">


In this model, three subjects are visible. Subject 3 receives messages sequentially from Subject 1 and Subject 2. Afterward, the Control Flow continues in Subject 3, and the other two subjects reach their End States. Thus, synchronization occurs again using the Send State and Receive State linkage, specifically within Subject 3! The main difference from [Variation 1](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%903:-Synchronization#pass-variation-1-synchronization-across-2-subjects) is that, in this case, two Control Flows are synchronized again, but this time, the ongoing Control Flow takes place within a new subject.


### PASS Variation 3: Synchronization with one Subject, preceded by a Pseudo Parallel Split through ChoiceSegment
<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/blob/main/Basic-Control-Flow-Patterns/WCP-3/wiki/WCP-3_Variation3_Overview.png?raw=true" alt="WCP-3_Variation3_Overview" width="800">

The model is the same as [Variation 3: Pseudo Split in WCP-2](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3). However, this time, we are focusing on the back part, namely the synchronization. Information about the front part of the Parallel Splits can be found [here](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3). In this model, the Control Flow is separated using the Choice Segment and eventually synchronized again through the same Choice Segment. However, it is essential to be cautious with this model, as the Choice Segment is not truly executed in parallel.

## Discussion
WCP-3 is widely utilized and also applied within PASS. However, caution should be exercised when using the Choice Segment to achieve the Parallel Split and subsequent synchronization, as it's execution is not parallel, as depicted in [WCP-2: Variation 3](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split#pass-variation-3-pseudo-parallel-split-with-choice-segment-and-subsequent-synchronization-wcp-3).



***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved July 27, 2023, from https://www.workflowpatterns.com