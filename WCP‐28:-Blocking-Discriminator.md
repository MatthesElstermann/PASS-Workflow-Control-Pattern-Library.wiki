The Blocking Discriminator pattern ensures processing only continues once all incoming paths have completed. Unlike the Structured Discriminator, which proceeds as soon as the first path is enabled, the Blocking Discriminator waits for the completion of all paths before moving forward. This pattern is useful for synchronizing all incoming paths to ensure all relevant information or conditions are considered before proceeding to the next step in the process.¹

## Petri-Net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp28.php) website.


## PASS Representation
The Blocking Discriminator pattern will be explained by an Use Case to get a better understanding of it. It is the same Use Case as in [WCP-9](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator). In this pattern it will still choose one path to go, so one service is booked, but before continueing on restarting the process it must wait for all side processes to be done which means all offers must be received.
There are two Variations: 
1. [Blocking Discriminator within a Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator#pass-variation-1-blocking-discriminator-within-a-subject) 
1. [Blocking Discriminator within a Subject with Multi Subject](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator#pass-variation-2-blocking-discriminator-within-a-subject-with-multi-subject).

### PASS Variation 1: Blocking Discriminator within a Subject
<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/92b2a744-abb7-4506-9993-61da5cdb03b8" width="900"/>


In this representation it showcases the Blocking Discriminator pattern by choosing one service to book and having to wait afterwards for the rest of the offers to be received. So that the process can only restart when all side tasks are done.


### PASS Variation 2: Blocking Discriminator within a Subject with Multi Subject
<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/dba16804-f2c6-42b6-9590-4707b9b75362" width="650"/>


This representation uses the same example as the above one just with a multi Subject instead of three single subjects. So it will only book a service when all offers are received and then continue with starting the process over. Which ensures that all side tasks are done.


***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 31, 2024, from https://www.workflowpatterns.com/