# Task Basics
## 1.1.1. Add Task
| Title | Description |
| ----- | ----------- |
| Name | TR_AddTask |
| User Story  | [US 01.01.01](../wiki/User-Stories#us-010101) |
| Participating&nbsp;Actors | Task Requester |
| Goal | Task Requester adds a new task to his or her list of tasks |
| Trigger | Task Requester clicks the "Add Task" button |
| Precondition | Task Requester has a title and description for the task to be added |
| Postcondition | A task is added to Task Requester's list of tasks with the inputted title and description and its status set to "requested" |
| Basic Flow | <ol><li>System prompts Task Requester to enter the task's title and description</li><li>Task Requester enters the task's title and description</li><li>System adds the task to Task Requester's list of tasks</li></ol> |
| Exceptions | <ul><li>**(1.1.1.00)** The inputted parameters represent a duplicate of another task in Task Requester's list of tasks:<br>&emsp;**1.** System prompts Task Requester to fix the input, informing him or her such a task already exists<br>&emsp;**2.** User cancels or changes the input and resubmits, and System re-evaluates the input</li><li>**(1.1.1.01)** One or more inputted parameters are invalid<br>&emsp;**1.** System prompts Task Requester to fix the input due to specific constraint violations<br>&emsp;**2.** Task Requester fixes the input<br>&emsp;**3.** The task is added to Task Requester's list of tasks</li></ul> |

## 1.2.1. View Tasks
| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | TR_ViewTaskMiniSummary |
| User Story  | [US 01.02.01](../wiki/User-Stories#us-010201) |
| Participating Actors | Task requester  |
| Goal  | Show the TR all current tasks they have created or need to manage with a small summary including: list of tasks; their titles; their statuses  |
| Trigger | Main landing of application is started |
| Precondition  | There are tasks for this user to be shown |
| Postcondition  | A list of tasks with status and titles is shown to the user  |
| Basic Flow  | 1. User loads application<br>2. List of tasks associated with the user is shown as a list  |
| Exceptions  | **1.2.1.00 - No tasks to show**<br>1. System prompts user that no tasks are available to view<br>2. User can create new tasks or accept warning<br>**1.2.01 - Connectivity lost, cannot sync new tasks**<br>1. Application informs user that tasks will be synchronized when connectivity restores  |

## 1.3.1. Edit Task
| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | TR_EditTask  |
| User Story  | [US 01.03.01](../wiki/User-Stories#us-010301) |
| Participating Actors | Task requester |
| Goal  | Edit details for any tasks under TR's management  |
| Trigger | TR selects a task to edit from list of their tasks  |
| Precondition  | There are tasks to edit; TR knows they edits they wish to make |
| Postcondition  | Task is changed accordingly, application updates to reflect this  |
| Basic Flow  | 1. User selects task to edit<br>2. New window shows<br>3. Application displays editable task details<br>4. User makes changes to task as desired<br>4. Application updates task to reflect changes  |
| Exceptions  | **1.3.1.00 - No tasks to show**<br>1. System prompts user that no tasks are available to edit<br>**1.3.1.01 - Connectivity lost, cannot sync new tasks**<br>1. Application informs user to try again later<br>**1.3.1.02 - Invalid input in editable field for task**<br>1. User is prompted to fix input<br>2. User fixes input<br>3. System saves edit and updates to reflect this  |

## 1.4.1. Delete Task
| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | TR_DeleteTask  |
| User Story  | [US 01.04.01](../wiki/User-Stories#us-010401) |
| Participating Actors | Task requester |
| Goal  | Remove a task from circulation that is under TR's management  |
| Trigger | TR selects a task to delete from the list of tasks under their care  |
| Precondition  | There are tasks to delete; TR knows which one to delete  |
| Postcondition  | The task is removed and data is updated to reflect this; app no longer shows task |
| Basic Flow  | 1. User selects task to delete<br>2. Confirmation request shows<br>3. If user picks yes, the task in question is deleted<br>4. Application updates to reflect this change  |
| Exceptions  | **1.4.1.00 - No tasks to show**<br>1. System prompts user that no tasks are available to delete<br>**1.4.1.01 - Connectivity lost, cannot sync changes**<br>1. If task is available offline, user is informed it will synchronize changes after connectivity restored |