The prerequisite for the Structured discriminator pattern is an AND Split and it must merge all of the branches to one single subsequent path. The thread of control is passed to the single subsequent path when the first incoming path is enabled it doesn't wait for the other paths to be enabled. While the thread of control is now passed on to the single subsequent path, the other incoming branches will continue with their tasks but it doesn't change the output of the merge since the single subsequent path can the power only be passed on once.¹

## Petri-Net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/advanced_branching/wcp9.php) website.

## PASS Representation






***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 31, 2024, from https://www.workflowpatterns.com