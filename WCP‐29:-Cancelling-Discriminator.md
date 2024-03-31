The functionality of the Cancelling Discriminator pattern is same as [WCP-28](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator) similar to [WCP-9](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator). WCP-29 is a workflow control pattern that allows a process to continue after one of its parallel branches completes, while also providing a mechanism to cancel the remaining branches. This pattern is useful in scenarios where the completion of any one parallel activity is sufficient for the process to proceed, but it's also necessary to ensure that the other parallel activities are halted or cancelled to avoid unnecessary work or conflicting outcomes.
description here¹

## Petri-net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp29.php) website.

## PASS Representation
To get an better understanding of the pattern it is showcased with the Use Case same as in [WCP-9](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator) and in [WCP-28](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator), but just extended and more complicated by using Guard Extensions.

### PASS Variation 1: Cancelling Discriminator across Subjects
![image](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/4f3eaf3e-1493-4c8a-9c13-43eb36ec77d9)


***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 31, 2024, from https://www.workflowpatterns.com/