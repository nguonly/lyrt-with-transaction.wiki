## Welcome to the lyrt-with-transaction wiki!

Some texts are extracted from the paper titles **Consistent Unanticipated Adaptation for Context-Dependent Applications** to appear in the COP'16.

This section focuses on runtime architecture that allows unanticipated adaptation by means of roles reloading. 

## Runtime Architecture
![Runtime Architecture](https://github.com/nguonly/lyrt-with-transaction/blob/master/runtime-architecture.png)

The architecture consists of 4 main components namely Preparation, Watcher Service, Unanticipated Adaptation and Dynamic Instance Binding Runtime. In these four components, there are 7 steps in total to be completed for adapting new behaviors. First, unknowingly new behaviors are required for application update. Second those behaviors are coded as roles and compiled (Prepa- ration). New roles are going to be bound to existing core objects; so that the core instances must be queried for identity from the runtime (Step 3) by a given tool. After that, the required unanticipated operations are configured in the Adaptation.xml in Step 4, whose structure is explained later. Next is a function of the Watcher Service, a daemon executing in a separate thread, that monitors the change of XML file and fires events to an Unanticipated Adaptation component. In step 5, the Unanticipated Adaptation component handles the parsing of XML files conforming to the adaptation operations that align with the API in the Runtime. In step 6, the runtime performs tasks with respect to instructions defined in XML file. Finally, in step 7, classes are reloaded and bound to particular running objects granting new behaviors.

### A Case Study of Snake Game
To demonstrate our effectiveness of role runtime unanticipated adaptation, we pick up the arcade board snake game that can be adapted during runtime by introducing new roles as a case study.

![Snake Game Diagram](https://github.com/nguonly/lyrt-with-transaction/blob/master/full-snake-diagram.png)