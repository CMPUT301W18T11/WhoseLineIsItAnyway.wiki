# Task Details
## 2.1. View Task
| Title                | Description  |
| :------------------- | :----------- |
| Name | ViewTask |
| User Story | [US02.01.01](../wiki/User-Stories#us-020101) |
| Participating Actors | Task Requester, Task Provider |
| Goal | View a task with details including title, description, status, and if it exists, the lowest bid |
| Trigger | Task requester or provider selects a mini-summary of the task from a list |
| Precondition | There are available tasks; the requester or provider knows which one to select |
| Postcondition | The full summary of a given task is displayed to the requester or provider by the system |
| Basic Flow | 1. Task is selected by user<br>2. System shows new screen<br>3. System displays full summary of selected task to user |
Exceptions | **2.1.00 - No tasks to show**<br>1. System prompts user that no tasks are available to view<br>2. User can create new tasks or accept warning |

## 2.2. Attach Status to Task (Requested, Bidded, Assigned, Done)
| Title                | Description  |
| :------------------- | :----------- |
| Name | TaskStatusPropertyDisplay |
| User Story | [US02.02.01](../wiki/User-Stories#us-020201) |
| Participating Actors | Task Requester, Task Provider |
| Goal | Have tasks that can display a status of requested, bidded, assigned, or done. |
| Trigger | Inherent to task; status changes dependent on how user manipulates the task |
| Precondition | A task exists to be modified |
| Postcondition | Dependent on user action, task will show an appropriate status |
| Basic Flow | 1. Task is selected by user<br>2. System shows new screen<br>3. User edits tasks (to assign, request, etc.)<br>4. System assigns a new status to the task |
| Exceptions | **2.2.00 - No tasks to show**<br>1. System prompts user that no tasks are available to view<br>2. User can create new tasks or accept warning |