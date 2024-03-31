The Structured Discriminator pattern requires an AND Split to merge all branches into a single subsequent path. Control is passed to this path as soon as the first incoming path is enabled, without waiting for the others. After control is transferred, other branches continue their tasks, but this doesn't affect the outcome of the merge, as control can only be passed once.¹

## Petri-Net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/advanced_branching/wcp9.php) website.

## PASS Representation
The Structured discriminator pattern will be shown by using a real life example to get a better understanding of it. The subject Marketing is the subject we are focusing on and looking at the behavior (SBD) of it. It requests offers, waits for them and then chooses one and **only** one offer.
There are two variations on how to model it: [Structured Discriminator within a Subject]() and [Structured Discriminator within a Subject with a Multi Subject]().

### PASS Variation 1: Structured Discriminator within a Subject 
![image](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/207ce306-5658-4488-ab71-a84507e1144a)

### PASS Variation 2: Structured Discriminator within a Subject with a Multi Subject
![image](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/bc02c4f9-7b4f-4aee-a214-53fbb1cd66c5)




***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 31, 2024, from https://www.workflowpatterns.com