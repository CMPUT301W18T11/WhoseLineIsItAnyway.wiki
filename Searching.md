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
| Basic Flow  | 1. User selects system option for “Search”<br>2. User is prompted to enter some keywords<br>3. User pushes ‘Search…’ to finalize their request<br>4. The application lists matching tasks with the status of ‘bidded’ or ‘requested’ or returns ‘None found’ if no results match |
<br>

## 4.2 | US 04.02.01

|||
| ------------- | ------------- |
| Name | ReturnResultsWithDetails  |
| User Story  | As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any). |
| Participating Actors | Task providers  |
| Goal  | All reported search results should include the requester username, title, status, and the lowest bid thus far |
| Trigger | User selects the “Search…” button and initiates a search |
| Precondition  | The task provider has keywords in mind to search for tasks |
| Postcondition  | If matching tasks are found, show these results to the Task provider and include the key data mentioned in the goal |
| Basic Flow  | 1. Search conducted<br>2. System returns all matching results with the key details mentioned in goal or none found, if nothing matched |