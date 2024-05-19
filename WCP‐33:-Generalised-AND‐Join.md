The "Generalized AND Join" pattern synchronizes multiple independent incoming paths, ensuring they bring the same added value. It requires an AND Split, with its branches processed at different times. This allows multiple states to be achieved on the paths through repeated AND Splits. The subsequent task starts only when all incoming paths reach a state that allows synchronization.¹

## Petri-net Representation
To have a look at the Petri-Net representations, visit the [workflowpatterns](http://www.workflowpatterns.com/patterns/control/new/wcp33.php) website.

## PASS Representation
To get an better understanding of the pattern, it is showcased with a similar Use Case as the patterns in this section. 
Customer service communicates with and assigns tasks to the various departments involved in the process (Marketing, Print Media, Secretariat). The Secretariat receives information and materials from the other departments.

### PASS Variation 1: Generalised AND-Join Across Two Subjects

<img src="https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/assets/120507810/fc07f7a6-b0a6-4cdd-bc30-683a8cb93344" width=900>

The SID illustrates the situation described above, but only the SBDs of Customer Service and Secretariat are needed to explain the pattern. The process starts in the SBD of Customer Service, where the required AND Split is depicted by three consecutive Send States, creating three independent branches and completing the Customer Service process. The subsequent task necessary for the pattern is the Do State "send welcome present" in the SBD of Secretariat. Synchronization for this task is achieved through three consecutive Receive States, ensuring the multiple branches are merged.


***
[1] "Workflow Control Patterns." Workflow Patterns. Retrieved May 20, 2024, from https://www.workflowpatterns.com/