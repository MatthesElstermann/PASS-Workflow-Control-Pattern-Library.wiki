The functionality of the Cancelling Discriminator pattern is same as [WCP-28](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator) similar to [WCP-9](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator). The Cancelling Discriminator is a workflow control pattern that allows a process to continue after one of its parallel branches completes, while also providing a mechanism to cancel the remaining branches. This pattern is useful in scenarios where the completion of any one parallel activity is sufficient for the process to proceed, but it's also necessary to ensure that the other parallel activities are halted or cancelled to avoid unnecessary work or conflicting outcomes.¹

## Petri-net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp29.php) website.

## PASS Representation
To get an better understanding of the pattern it is showcased with the Use Case same as in [WCP-9](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%909:-Structured-Discriminator) and in [WCP-28](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%9028:-Blocking-Discriminator), but just extended and more complicated by using Guard Extensions.

### PASS Variation 1: Cancelling Discriminator across Subjects
![image](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/4f3eaf3e-1493-4c8a-9c13-43eb36ec77d9)

In this representation two SBD's are important to understand the Cancelling Discriminator pattern. While the SBD: Marketing showcases only the behavior of the subject Marketing. The other SBD represents the behavior for the subjects Call Center, print Media and web media since their behavior is similar and a distinguish between these is not neccessary for this pattern. 

In the SBD of subject Marketing the Cancelling DIscriminator pattern starts by choosing one path to take which means booking one service. After booking a service the process continues with sending the message "offer allocated" to the remaining subjects. Which then leads to trigger the Guard Receive State in the SBD's of the remaining subjects. This causes the instance of the process to end in the remaining subjects.

***

[1] "Workflow Control Patterns." Workflow Patterns. Retrieved March 31, 2024, from https://www.workflowpatterns.com/