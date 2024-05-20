The Local Synchronizing Merge pattern involves merging two or more branches that diverged earlier in the process into a single subsequent branch. The process continues when each active incoming branch has been enabled. The number of branches requiring synchronization is determined based on locally available information, either communicated directly by the diverging construct or derived from local data.¹

## Petri-net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp37.php) website.


## PASS Representation

To better understand the pattern, it is showcased with a similar use case as the other patterns in this section. The main process to examine is the SBD of Marketing, as it illustrates the Split and the resulting merge in this subject's behavior. The other SBDs show the multiple parallel branches and their dynamic choices. There are two variations of this pattern:

* [PASS Variation 1: Local Synchronizing Merge with only dynamic choices](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9037:-Local-Synchronizing-Merge#pass-variation-1-local-synchronizing-merge-with-only-dynamic-choices)
* [PASS Variation 2: Local Synchronizing Merge with only one dynamic choice featuring a Choice Segment](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9037:-Local-Synchronizing-Merge#pass-variation-2-local-synchronizing-merge-with-only-one-dynamic-choice-featuring-a-choice-segment).


### PASS Variation 1: Local Synchronizing Merge with only dynamic choices



<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/33304ccd-8e09-4a06-8c02-f401beb085a0" width=1000>






### PASS Variation 2: Local Synchronizing Merge with only one dynamic Choice featuring a Choice Segment

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/c140ad54-dbb5-4c0e-b2d0-90656c06c4d3" alt="WCP-37_Variation2_Overview" width="600">





***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved May 20, 2024, from https://www.workflowpatterns.com/