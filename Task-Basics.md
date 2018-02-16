# Task Basics
## 1.1.1. Add Task
| Title | Description |
| :---- | :---------- |
| Name | AddTask |
| Participating&nbsp;Actors | Task Requester |
| Goal | To add a new task to User's list of tasks. |
| Trigger | User clicks the "Add Task" button. |
| Precondition | User has a title and description for the task to be added. |
| Postcondition | A task is added to User's list of tasks with the inputted title and description and its status set to "requested". |
| Basic&nbsp;Flow | <ol><li>System prompts User to enter the task's title and description.</li><li>User enters the task's title and description.</li><li>System adds the task to User's list of tasks.</li></ol> |
| Exceptions | **(1.1.1.00)** The inputted parameters represent a duplicate of another task in User's list of tasks:<ol><li>System informs User such a task already exists.</li><li>System prompts User to fix the input.</li><li>User cancels the operation or submits fixed input and System evaluates the fixed input.</li></ol>**(1.1.1.01)** One or more inputted parameters are invalid:<ol><li>System informs User the input is invalid.</li><li>System prompts User to fix the input.</li><li>User fixes the input.</li><li>System adds the task too User's list of tasks.</li></ol> |
| Related&nbsp;Artifacts | [US 01.01.01](../wiki/User-Stories#us-010101) |

## 1.2.1. View Tasks
| Title | Description |
| :---- | :---------- |
| Name | ViewTasks |
| Participating&nbsp;Actors | Task Requester |
| Goal | To display the title and status of each task owned by User. |
| Trigger | User navigates to a task list screen. |
| Precondition | User's list of tasks is non-empty. |
| Postcondition | The title and status of each task owned by User are displayed. |
| Basic&nbsp;Flow | <ol><li>User navigates to the application's main page.</li><li>User's list of tasks is displayed. |
| Exceptions | **(1.2.1.00)** User has no tasks to display:<ol><li>System informs User he or she has no tasks to view.</li></ol>**(1.2.1.01)** A server connection cannot be established:<ol><li>System informs User his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US 01.02.01](../wiki/User-Stories#us-010201) |

## 1.3.1. Edit Task
| Title | Description |
| :---- | :---------- |
| Name | EditTask |
| Participating&nbsp;Actors | Task Requester |
| Goal | To edit details of a task owned by User. |
| Trigger | User selects a task to edit from a list of his or her tasks. |
| Precondition | There is a task to edit and Task Requestor has changes to make. |
| Postcondition | The task's details are updated. |
| Basic&nbsp;Flow | <ol><li>User selects a task to edit.</li><li>System displays a task editing screen preloaded with the task's details.</li><li>User edits task details and submits his or her changes.</li><li>System updates task details and returns to the previous screen. |
| Exceptions  | **(1.3.1.00)** The inputted parameters represent a duplicate of another task in User's list of tasks:<ol><li>System informs User such a task already exists.</li><li>System prompts User to fix the input.</li><li>User cancels the operation or submits fixed input and System evaluates the fixed input.</li></ol>**(1.3.1.01)** One or more inputted parameters are invalid:<ol><li>System informs User the input is invalid.</li><li>System prompts User to fix the input.</li><li>User fixes the input.</li><li>System adds the task too User's list of tasks.</li></ol>**(1.3.1.02)** A server connection cannot be established:<ol><li>System informs User his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US 01.03.01](../wiki/User-Stories#us-010301) |

## 1.4.1. Delete Task
| Title | Description |
| :---- | :---------- |
| Name | DeleteTask |
| Participating&nbsp;Actors | Task Requester |
| Goal | To delete a task owned by User. |
| Trigger | User selects a task to delete from a list of his or her tasks. |
| Precondition | User has a task to delete. |
| Postcondition | The task is removed from User's list of tasks. |
| Basic&nbsp;Flow | 1. User selects task to delete<br>2. Confirmation request shows<br>3. If user picks yes, the task in question is deleted<br>4. Application updates to reflect this change |
| Exceptions | **(1.4.1.00)** A server connection cannot be established:<ol><li>System informs User his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US 01.04.01](../wiki/User-Stories#us-010401) |
