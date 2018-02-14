# Task Assigned
## 6.1 Display Assigned Tasks with Properties (TR Username, task title, task status, accepted bid)

|||
| ------------- | ------------- |
| Name | ShowAssignedTasksWithProperties |
| User Story  | [US 06.01.01](../wiki/User-Stories#us-060101) |
| Participating Actors | Task providers  |
| Goal  | View assigned tasks with important properties displayed to the provider fulfilling them |
| Trigger | Provider selects a task from list of successful bids (tasks assigned to him) |
| Precondition  | The Task provider knows the keywords they wish to search for and has entered them |
| Postcondition  | If matching tasks are found, show these results to the Task provider   |
| Basic Flow  | 1. User selects system option for “Search”<br>2. User is prompted to enter some keywords<br>3. User pushes ‘Search…’ to finalize their request<br>4. The application lists matching tasks with the status of ‘bidded’ or ‘requested’ or returns ‘None found’ if no results match |
<br>

## 1.2. View Tasks
### User Story
As a task requester, I want to view a list of my tasks, with their titles and statuses.

## 1.3. Edit Task
### User Story
As a task requester, I want to edit the details for any one of my tasks.

## 1.4. Delete Task
### User Story
As a task requester, I want to delete a task of mine.