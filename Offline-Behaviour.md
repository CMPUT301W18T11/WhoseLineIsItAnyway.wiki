# Offline behavior
## 8.1. Add Tasks Offline/Sync Tasks when Online

|||
| ---------------- | ---------------- |
| Name | TR_AddEditOffline  |
| User Story  | [US 08.01.01](../wiki/User-Stories#us-080101) |
| Participating Actors | Task Requester |
| Goal  | Task Requester adds a new task or edits existing task while offline; changes synchronize once connectivity is regained.|
| Trigger | 1. Task Requester clicks "Add Task" button while offline.<br> 2. OR Task Requester clicks on existing task from list, while offline.|
| Precondition  | 1. Task Requester has a title and description for the task, or knows the edits they wish to make(and the edits are valid), and is offline. |
| Postcondition  | 1. (If Add Task was clicked)A new task is added to Task Requester's tasks list, with initial status: requested; changes take place automatically once connectivity is established. <br> 2. (If existing task was clicked) Edits are successfully logged.Changes take place once connectivity is regained. |
| Basic Flow  | 1. System prompts Task Requester to enter task title and description.<br> 2. Task Requester enters task title and description.<br> 3. System adds the task to Task Requester's tasks list while offline. <br> 4. Once system connects to serve, system synchronizes changes.|
| Exceptions  | 1.1.00 - The task to add is a duplicate<br>1.1.01 - Task incorrectly filled out  |