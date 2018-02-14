# Task Basics
## 4.1 | US 04.01.01

|||
| ------------- | ------------- |
| Name | SearchIncompleteTasksByDescriptionKeywords  |
| User Story  | As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords. |
| Participating Actors | Task providers  |
| Goal  | Report back all incomplete tasks with descriptions that match keywords or that none were found |
| Trigger | User selects the “Search…” button and initiates a search |
| Precondition  | The Task provider knows the keywords they wish to search for and has entered them |
| Postcondition  | If matching tasks are found, show these results to the Task provider   |
| Basic Flow  | <ol><li>User selects system option for “Search”</li><li>User is prompted to enter some keywords</li><li>User pushes ‘Search…’ to finalize their request</li><li>The application lists matching tasks with the status of ‘bidded’ or ‘requested’ or returns ‘None found’ if no results match</li></ol> |

## 1.2. View Tasks
### User Story
As a task requester, I want to view a list of my tasks, with their titles and statuses.

## 1.3. Edit Task
### User Story
As a task requester, I want to edit the details for any one of my tasks.

## 1.4. Delete Task
### User Story
As a task requester, I want to delete a task of mine.