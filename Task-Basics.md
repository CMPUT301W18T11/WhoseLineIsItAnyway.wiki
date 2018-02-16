# Task Basics
## 1.1.1. Add Task
| Title | Description |
| ----- | ----------- |
| Name | AddTask |
| User Story  | [US 01.01.01](../wiki/User-Stories#us-010101) |
| Participating&nbsp;Actors | Task Requester |
| Goal | Task Requester adds a new task to his or her list of tasks |
| Trigger | Task Requester clicks the "Add Task" button |
| Precondition | Task Requester has a title and description for the task to be added |
| Postcondition | A task is added to Task Requester's list of tasks with the inputted title and description and its status set to "requested" |
| Basic Flow | <ol><li>System prompts Task Requester to enter the task's title and description</li><li>Task Requester enters the task's title and description</li><li>System adds the task to Task Requester's list of tasks</li></ol> |
| Exceptions | <ul><li>**(1.1.1.00)** The inputted parameters represent a duplicate of another task in Task Requester's list of tasks:<ol><li>System informs Task Requester such a task already exists</li><li>System prompts Task Requester to fix the input</li><li>Task Requester cancels or changes the input and resubmits, and System re-evaluates the input</li></ol></li><li>**(1.1.1.01)** One or more inputted parameters are invalid<ol><li>System informs Task Requester the input is invalid</li><li>System prompts Task Requester to fix the input</li><li>Task Requester fixes the input</li><li>System adds the task too Task Requester's list of tasks</li></ol></li></ul> |

## 1.2.1. View Tasks
| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | ViewTasks |
| User Story  | [US 01.02.01](../wiki/User-Stories#us-010201) |
| Participating Actors | Task Requester  |
| Goal  | Display the title and status of each task owned by Task Requester |
| Trigger | Task Requester navigates to the application's home screen |
| Precondition  | Task Requester's list of tasks is not empty |
| Postcondition  | The title and status of each task owned by Task Requester are displayed |
| Basic Flow  | <ol><li>Task Requester navigates to the application's main page</li><li>Task Requester's list of tasks is displayed |
| Exceptions  | <ul><li>**(1.2.1.00)** Task Requester has no tasks to display<ol><li>System informs Task Requester he or she has no tasks to view</li></ol></li><li>**(1.2.01)** A server connection cannot be established<ol><li>System informs Task Requester his or her list of tasks will be made available the next time server connection is established</li></ol></li></ul> |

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