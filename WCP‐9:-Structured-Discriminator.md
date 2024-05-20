The Structured Discriminator pattern requires an AND Split to merge all branches into a single subsequent path. Control is passed to this path as soon as the first incoming path is enabled, without waiting for the others. After control is transferred, other branches continue their tasks, but this doesn't affect the outcome of the merge, as control can only be passed once.¹

## Petri-Net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/advanced_branching/wcp9.php) website.

## PASS Representation
The Structured discriminator pattern will be shown by using a real life example to get a better understanding of it. The subject Marketing is the subject we are focusing on and looking at the behavior (SBD) of it. It requests offers, waits for them and then chooses one and **only** one offer.
There are two variations on how to model it: 
1. [Structured Discriminator within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator#pass-variation-1-structured-discriminator-within-a-subject) 
1. [Structured Discriminator within a Subject with a Multi Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator#pass-variation-2-structured-discriminator-within-a-subject-with-a-multi-subject).

### PASS Variation 1: Structured Discriminator within a Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/207ce306-5658-4488-ab71-a84507e1144a" width=900>

The Structured Discriminator pattern can be found within and after the Receive state "wait for offers and choose one" since it can receive multiple offers but only book one service. So the main subsequent path will only continue for the first service booked, while it can still receive offers, but they can't trigger the subsequent path.

### PASS Variation 2: Structured Discriminator within a Subject with a Multi Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/bc02c4f9-7b4f-4aee-a214-53fbb1cd66c5" width=650>

It is the same Use Case as in [Variation 1](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator#pass-variation-1-structured-discriminator-within-a-subject) but it works with a Multi Subject. Due to the cardinality restriction it will only receive one offer and book one service. So the power of control is passed on with the service booked, while the other subjects can still place an offer to the Marketing subject but it can't trigger the subsequent path.


***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 31, 2024, from https://www.workflowpatterns.com