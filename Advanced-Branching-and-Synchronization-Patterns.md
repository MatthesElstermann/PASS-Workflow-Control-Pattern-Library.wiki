The "Advanced Branching and Synchronization" pattern group encompasses complex patterns involving a series of branching and merging of process paths. Given their frequent reflection in business processes, they are deemed highly significant. However, many orchestrated modeling notations do not always directly support these "Advanced Branching and Synchronization" patterns. This chapter abstractly describes these patterns and implements them through choreographed modeling, illustrated by practical examples.


* [WCP-1 Sequence](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%901:-Sequence-Pattern): In this pattern, activities are executed sequentially, one after another, following a defined order. It represents a linear flow of activities where each activity depends on the successful completion of the previous one.

* [WCP-2 Parallel Split](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%902:-Parallel-Split): This pattern enables parallel execution of activities. It represents a split in the process flow where multiple activities can be executed simultaneously, independent of each other.

* [WCP-3 Synchronization](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%903:-Synchronization): This pattern is used to synchronize parallel branches in the process flow. It represents a join point where multiple parallel flows converge, ensuring that all parallel activities have completed before proceeding further.

* [WCP-4 Exclusive Choice](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%904:-Exclusive-Choice): In this pattern, a decision is made based on a condition, leading to different possible paths in the process flow. It represents a branching structure where only one of the available paths is selected based on the evaluation of conditions.

* [WCP-5 Simple Merge](https://github.com/MatthesElstermann/PASS-Workflow-Control-Pattern-Library/wiki/WCP%E2%80%905:-Simple-Merge): This pattern corresponds to the merging of multiple process flows into a single flow. It represents a point where different paths in the process flow converge after branching, bringing the flow back together.


These Basic Control Flow Patterns provide a foundation for modeling and analyzing the control flow aspects of business processes. By applying these patterns, process analysts can effectively represent various control flow scenarios and gain insight into process behaviors and dependencies