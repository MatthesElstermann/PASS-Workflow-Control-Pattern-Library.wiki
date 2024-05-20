By looking closer at each of the patterns, it is clear that they are interconnected. Thats why it is easier to show the patterns together at one Use Case.

### WCP-6: Multi-Choice
The branch diverges into two or more branches. It is similar to [WCP-4: Exclusive Choice](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice) since the decision which branch or branches to proceed on is made at runtime. The difference is that the thread of control can be here passed to multiple branches and in WCP-4 it is only passed to one branch.¹

### WCP-7: Structured Synchronizing Merge
Merging two or more branches from an earlier Multi-Choice construct to a single branch. In order to pass the thread of control to the subsequent branch, all active incoming branches must be enabled.¹

### WCP-8: Multi Merge
Merging two or more branches to a single branch. The difference to WCP-7 is that in this pattern the thread of control goes immediately to the subsequent branch without waiting for the other incoming branches to be enabled.¹

## Petri-Net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/) website

## PASS Representation
For an better understanding of the patterns, an example where an Emergency hotline can despatche the police, the firefighters and the ambulance. Since this page contains three workflow control patterns (WCP-6, WCP-7 and WCP-8) not all of the following representations include all patterns. Thats why for each model it is written in the topic in brackets which pattern(s) it represents.

The first two variations demonstrate only WCP-6: 
1. [Multi Choice within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%906:-Multi%E2%80%90Choice,-WCP%E2%80%907:--Structured-Synchronizing-Merge,-WCP%E2%80%908:-Multi-Merge#pass-variation-1-wcp-6-multi-choice-within-a-subject) 
1. [Multi Choice within a Subject with Choice Segment](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%906:-Multi%E2%80%90Choice,-WCP%E2%80%907:--Structured-Synchronizing-Merge,-WCP%E2%80%908:-Multi-Merge#pass-variation-2-wcp-6-multi-choice-within-a-subject-with-choice-segment).

In the remaining variations WCP-6 is covered aswell as WCP-7 and WCP-8: 

3. [Multi and Structured Synchronizing Merge within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%906:-Multi%E2%80%90Choice,-WCP%E2%80%907:--Structured-Synchronizing-Merge,-WCP%E2%80%908:-Multi-Merge#pass-variation-3-wcp-6wcp-7wcp-8-multi-and-structured-synchronizing-merge-within-a-subject)
4. [Multi Choice, Multi- and Structured Synchronizing Merge within a Subject with Choice Segment](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%906:-Multi%E2%80%90Choice,-WCP%E2%80%907:--Structured-Synchronizing-Merge,-WCP%E2%80%908:-Multi-Merge#pass-variation-4-wcp-6wcp-7wcp-8--multi-choice-multi--and-structured-synchronizing-merge-within-a-subject-with-choice-segment) 
5. [Multi Choice, Multi- and Structured Synchronizing Merge with Multi Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%906:-Multi%E2%80%90Choice,-WCP%E2%80%907:--Structured-Synchronizing-Merge,-WCP%E2%80%908:-Multi-Merge#pass-variation-5-wcp-6wcp-7wcp-8-multi-choice-multi--and-structured-synchronizing-merge-with-multi-subject).


### PASS Variation 1 (WCP-6): Multi Choice within a Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/285c8c39-8819-40c3-9f51-36c5730797a9" width=800>

In this image WCP-6 is modeled, the Multi Choice can be found in the SBD of the Emergency Hotline (right image). Since the Do State "Decide on action" has multiple outgoings.


### PASS Variation 2 (WCP-6): Multi Choice within a Subject with Choice Segment

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/d76729a0-bd7e-4a1c-9105-a3f2742ce3a9" width=800>

This model showcases WCP-6 aswell. The Multi Choice can be found in the SBD of the Emergency Hotline (right image) again. The difference in this representation is that a Choice Segment is used to model the multiple choices the subject can take. Important to note is that each of the paths is optional, so that it actually is a choice.

### PASS Variation 3 (WCP-6&WCP-7&WCP-8): Multi and Structured Synchronizing Merge within a Subject

<img src=https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/f34e364e-2a2c-4673-bb26-b148188ef639 width=800>

The first half of the SBD of Emergency hotline is already explained in [Variation 1](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%906:-Multi%E2%80%90Choice,-WCP%E2%80%907:--Structured-Synchronizing-Merge,-WCP%E2%80%908:-Multi-Merge#pass-variation-1-wcp-6-multi-choice-within-a-subject) and this covers **WCP-6**.
**WCP-7** can be found in the second half of the SBD of Emergency Hotline. The Receive Transition "all site reports received, commence case" makes sure that all site reports are received before continueing with the process.
**WCP-8** can be found in the first half of the SBD of Emergency Hotline since the three Send Transitions are merged in the "Decide on action" Do State and there is no waiting fotr other incoming branches such as in WCP-7 with "all site reports received, commence case".


### PASS Variation 4 (WCP-6&WCP-7&WCP-8):  Multi Choice, Multi- and Structured Synchronizing Merge within a Subject with Choice Segment

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/edfe4789-55df-44ed-a3c6-847c27b9ca1c" width = 1000>

**WCP-6** can be found at the start of the Choice Segment because it is multiple Choice due to the Choice Segment, same as in [Variation 2](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%906:-Multi%E2%80%90Choice,-WCP%E2%80%907:--Structured-Synchronizing-Merge,-WCP%E2%80%908:-Multi-Merge#pass-variation-2-wcp-6-pseudo-multi-choice-within-a-subject-with-choice-segment).
**WCP-7** and **WCP-8** are represented through the merge at the end of the Choice Segment and because each of the paths is optional.




### PASS Variation 5 (WCP-6&WCP-7&WCP-8): Multi Choice, Multi- and Structured Synchronizing Merge with Multi Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/a01fb818-54d7-4e8c-b143-35b6256f1cd9" width=600>

**WCP-6** is represented in the Send Transition because it includes cardinality. That means that the subject Emergency hotline will despatch a call to 0 till maximum 3 Emergency services which is multiple choice. 
**WCP-7** and **WCP-8** are represented in the Receive Transition which has the condition to wait for site reports from all known till it continues with the process. So there takes the merging process place.




***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 29, 2024, from https://www.workflowpatterns.com