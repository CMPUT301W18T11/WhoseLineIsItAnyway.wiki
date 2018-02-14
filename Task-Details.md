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
| Basic Flow | 1. Task is selected by user</br>2. System shows new screen</br>3. System displays full summary of selected task to user |

## 2.2. Case-Name
### User Story
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.