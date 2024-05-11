The Blocking Partial Join (WCP 31) merges parallel branches into a single subsequent branch after prior divergences, activating it once a specified subset of branches (n) is enabled. The join resets only after all active branches have been completed, blocking further activations until this reset. The [Structured Partial Join (WCP 30)](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9030:-Structured-Partial-Join) also merges branches but allows subsequent activations after the reset. The primary difference is that WCP 31 enforces stricter control, ensuring exclusive execution by preventing branch overlaps, while [WCP 30](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9030:-Structured-Partial-Join) provides more flexibility for repeated activations.¹

## Petri-net Representation

To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp31.php) website.

## PASS Representation
To get an better understanding of the pattern it is showcased with the same Use Case as in [WCP-9](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator), in [WCP-28](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator), in [WCP-29](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9029:-Cancelling-Discriminator) and in [WCP-30](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9030:-Structured-Partial-Join)


### PASS Variation 1: Blocking Partial Join within a Subject

![WCP-31_Variation1_Overview](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/a166d9e3-79a9-494f-8fe7-5e760d24a26e)
This representation is similar to the [Variation 1 of WCP-30](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9031:-Blocking-Partial-Join#pass-variation-1-blocking-partial-join-within-a-subject) since WCP-31 is the more expanded strict version of WCP-30. The only difference is that after the service is booked in WCP-31 you need to wait for the other branch to be finished and finally merged to the construct.


***
[1] "Workflow Control Patterns." Workflow Patterns. Retrieved May 11, 2024, from https://www.workflowpatterns.com/