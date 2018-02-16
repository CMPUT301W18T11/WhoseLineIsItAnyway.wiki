# 1. Task Basics
## 1.1.1. Add Task
| Title | Description |
| :---- | :---------- |
| Name | AddTask |
| Participating&nbsp;Actors | Task Requester |
| Goal | To add a new task to Task Requester's list of tasks. |
| Trigger | Task Requester clicks the "Add Task" button. |
| Precondition | Task Requester has a title and description for the task to be added. |
| Postcondition | A task is added to Task Requester's list of tasks with the inputted title and description and its status set to "requested". |
| Basic&nbsp;Flow | <ol><li>System prompts Task Requester to enter the task's title and description.</li><li>Task Requester enters the task's title and description.</li><li>System adds the task to Task Requester's list of tasks.</li></ol> |
| Exceptions | **(1.1.1.00)** The inputted parameters represent a duplicate of another task in Task Requester's list of tasks:<ol><li>System informs Task Requester such a task already exists.</li><li>System prompts Task Requester to fix the input.</li><li>Task Requester cancels the operation or submits fixed input and System evaluates the fixed input.</li></ol>**(1.1.1.01)** One or more inputted parameters are invalid:<ol><li>System informs Task Requester the input is invalid.</li><li>System prompts Task Requester to fix the input.</li><li>Task Requester fixes the input.</li><li>System adds the task too Task Requester's list of tasks.</li></ol> |
| Related&nbsp;Artifacts | [US 01.01.01](../wiki/User-Stories#us-010101) |

## 1.2.1. View Tasks
| Title | Description |
| :---- | :---------- |
| Name | ViewTasks |
| Participating&nbsp;Actors | Task Requester |
| Goal | To display the title and status of each task owned by Task Requester. |
| Trigger | Task Requester navigates to a task list screen. |
| Precondition | Task Requester's list of tasks is non-empty. |
| Postcondition | The title and status of each task owned by Task Requester are displayed. |
| Basic&nbsp;Flow | <ol><li>Task Requester navigates to the application's main page.</li><li>Task Requester's list of tasks is displayed. |
| Exceptions | **(1.2.1.00)** Task Requester has no tasks to display:<ol><li>System informs Task Requester he or she has no tasks to view.</li></ol>**(1.2.1.01)** A server connection cannot be established:<ol><li>System informs Task Requester his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US 01.02.01](../wiki/User-Stories#us-010201) |

## 1.3.1. Edit Task
| Title | Description |
| :---- | :---------- |
| Name | EditTask |
| Participating&nbsp;Actors | Task Requester |
| Goal | To edit details of a task owned by Task Requester. |
| Trigger | Task Requester selects a task to edit from a list of his or her tasks. |
| Precondition | There is a task to edit and Task Requestor has changes to make. |
| Postcondition | The task's details are updated. |
| Basic&nbsp;Flow | <ol><li>Task Requester selects a task to edit.</li><li>System displays a task editing screen preloaded with the task's details.</li><li>Task Requester edits task details and submits his or her changes.</li><li>System updates task details and returns to the previous screen. |
| Exceptions  | **(1.3.1.00)** The inputted parameters represent a duplicate of another task in Task Requester's list of tasks:<ol><li>System informs Task Requester such a task already exists.</li><li>System prompts Task Requester to fix the input.</li><li>Task Requester cancels the operation or submits fixed input and System evaluates the fixed input.</li></ol>**(1.3.1.01)** One or more inputted parameters are invalid:<ol><li>System informs Task Requester the input is invalid.</li><li>System prompts Task Requester to fix the input.</li><li>Task Requester fixes the input.</li><li>System adds the task too Task Requester's list of tasks.</li></ol>**(1.3.1.02)** A server connection cannot be established:<ol><li>System informs Task Requester his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US 01.03.01](../wiki/User-Stories#us-010301) |

## 1.4.1. Delete Task
| Title | Description |
| :---- | :---------- |
| Name | DeleteTask |
| Participating&nbsp;Actors | Task Requester |
| Goal | To delete a task owned by Task Requester. |
| Trigger | Task Requester selects a task to delete from a list of his or her tasks. |
| Precondition | Task Requester has a task to delete. |
| Postcondition | The task is removed from Task Requester's list of tasks. |
| Basic&nbsp;Flow | 1. Task Requester selects task to delete<br>2. Confirmation request shows<br>3. If Task Requester picks yes, the task in question is deleted<br>4. Application updates to reflect this change |
| Exceptions | **(1.4.1.00)** A server connection cannot be established:<ol><li>System informs Task Requester his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US 01.04.01](../wiki/User-Stories#us-010401) |

# 2. Task Details
## 2.1.1. View Task
| Title | Description |
| :---- | :---------- |
| Name | ViewTask |
| Participating&nbsp;Actors | Task Requester or Task Provider |
| Goal | To display a task's details: its title, description, status, and—if applicable—the lowest bid on it. |
| Trigger | Requester/Provider selects a task from a list of tasks. |
| Precondition | Requester/Provider has a task he or she wants to view. |
| Postcondition | The selected task's details are displayed to Requester/Provider. |
| Basic&nbsp;Flow | <ol><li>Requester/Provider selects a task.</li><li>System displays a task details screen filled with the selected task's details. |
| Related&nbsp;Artifacts | [US02.01.01](../wiki/User-Stories#us-020101) |

# 3. User Profile
# 4. Searching
# 5. Task Bidding
# 6. Task Assigned
# 7. Task Done
# 8. Offline Behaviour
# 9. Photographs
# 10. Geolocation and Maps