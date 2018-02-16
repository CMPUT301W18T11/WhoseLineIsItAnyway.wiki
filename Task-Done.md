## 7.1. Change Task Status to Done On Completion
| Title                | Description  |
| :------------------- | :----------- |
| Name | SetTaskDoneOnCompletion |
| Participating Actors | Task Requester |
| Goal | Upon completing a task, set its status to done |
| Trigger | Task requester selects a task and clicks to set it as finished. |
| Precondition | There are available tasks; the requester knows which one to select; the task has been completed; task not already completed |
| Postcondition | The task is updated by the system to show its status as Done |
| Basic Flow | 1. Task is selected by the task requester from a list<br>2. The task requester clicks a button to set the selected task as done<br>3. System updates the record to show a status of completed<br>4. All users see updated status 'Done' on the task |
| Exceptions  | **7.1.00 - Task is already set done** <br> 1. User is notified that the task is already set to done |
| Related&nbsp;Artifacts | [US 07.01.01](../wiki/User-Stories#us-070101) |

## 7.2. Change Assigned Task Status to 'Requested' When It Is Not Completed
| Title                | Description  |
| :------------------- | :----------- |
| Name | SetAssignedTaskStatusRequested |
| Participating Actors | Task Requester |
| Goal | Set a task's status as 'requested' when it is incomplete following 'assigned' status |
| Trigger | Task requester selects a task and clicks to set it as requested. |
| Precondition | There are available tasks; the requester knows which one to select; the task has been assigned; task status is not already set to 'requested' |
| Postcondition | The task is updated by the system to show its status as 'requested' |
| Basic Flow | 1. Task is selected by the task requester from a list<br>2. The task requester clicks a button to set the selected task as requested<br>3. System updates the record to show a status of 'requested'<br>4. All users see updated status 'Requested' on the task |
| Exceptions  | **7.2.00 - Task has not been assigned**<br> 1. User notified that the task has not been set to assigned <br> **7.2.01 - Task already marked as 'requested'** <br> 1. User is notified that the task has already been marked as requested |
| Related&nbsp;Artifacts | [US 07.02.01](../wiki/User-Stories#us-070201) |