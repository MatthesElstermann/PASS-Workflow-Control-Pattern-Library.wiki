The Cancelling Partial Join pattern (WCP-32) allows multiple branches to converge into a single branch. The process continues when a specified number (n) of these branches are completed, which is less than the total number (m). The remaining branches are then cancelled.¹

## Petri-net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp32.php) website.

## PASS Representation
To get an better understanding of the pattern, it is showcased with the same Use Case as the patterns before.

### PASS Variation 1: Cancelling Partial Join within a Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/7d2e6e6b-c405-4d99-9e8a-29495e9d9f4b" width=2000>


The SID of the process model is the same as in [WCP-29: Cancelling Discriminator](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9029:-Cancelling-Discriminator), as both are "Cancelling" patterns and use Guard Extensions to achieve this. Additionally, the SBDs of all Subjects, except for Marketing, are the same.

The SBD of Marketing is comparable to previous WCPs. It features a parallel split with three consecutive Send States, creating multiple parallel branches. The convergence of these branches into a single one is managed by two consecutive Receive States. Up to this point, the SBD is the same as in [WCP-31: Blocking Partial Join](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9031:-Blocking-Partial-Join) and [WCP-30: Structured Partial Join](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9030:-Structured-Partial-Join#wcp-30-structured-partial-join).

The primary difference with this WCP is that the remaining branches are cancelled by sending them the message "offer allocated," which terminates their process by activating the Guard Receive State.

***
[1] "Workflow Control Patterns." Workflow Patterns. Retrieved May 20, 2024, from https://www.workflowpatterns.com/