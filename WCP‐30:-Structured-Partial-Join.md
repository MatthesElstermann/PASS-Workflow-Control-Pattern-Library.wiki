The Structured Partial Join (WCP 30) pattern merges parallel branches into a single subsequent branch once a specified subset (n) of the incoming branches has been enabled. This number is less than the total number of branches (m). The join construct resets after all active branches have completed. The join operates in a structured context, ensuring that it merges branches from a preceding Parallel Split in the workflow.¹
## Petri-net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp30.php) website.

## PASS Representation

To get an better understanding of the pattern it is showcased with the same Use Case as in [WCP-9](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator), in [WCP-28](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator) and in [WCP-29](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9029:-Cancelling-Discriminator). 
In PASS there are two ways to represent this pattern:
1. [Structured Partial Join within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9030:-Structured-Partial-Join#pass-variation-1-structured-partial-join-within-a-subject)
1. [Structured Partial Join within a Subject featuring a Multi Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9030:-Structured-Partial-Join#pass-variation-2-structured-partial-join-within-a-subject-featuring-a-multi-subject)


### PASS Variation 1: Structured Partial Join within a Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/6970af12-a651-4f24-b4e4-b787e9acf4b2" alt="WCP-30_Variation1_Overview" width="900">

In this workflow control pattern, only the SBD of Marketing is crucial for understanding. Due to the presence of three consecutive Send States, three parallel branches are active. Two of these branches are merged by two consecutive Receive States. When two of the three incoming branches are combined into a single subsequent branch (the Do State in the SBD), the pattern concludes.


### PASS Variation 2: Structured Partial Join within a Subject featuring a Multi Subject

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/082a4f34-2c4d-4e01-a756-a5917e7343e4" alt="WCP-30_Variation2_Overview" width="600">

This representation closely resembles Variation 1, differing only in the use of an Interface Multi Subject instead of three specific Interface Subjects. The Send State still serves as the starting point of the parallel split, and the Receive State merges the previously diverged branches into a single subsequent branch. Notably, at least two incoming branches must be merged, with a maximum of m-1, where m represents the total number of parallel branches (depicted wrong).



***
[1] "Workflow Control Patterns." Workflow Patterns. Retrieved May 11, 2024, from https://www.workflowpatterns.com/
