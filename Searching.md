# Task Basics
## 4.1 Search Incomplete Tasks by Keywords
| **Title** | **Description** |
| ------------- | ------------- |
| Name | SearchIncompleteTasksByDescriptionKeywords  |
| User Story  | [US 04.01.01](../wiki/User-Stories#us-040101) |
| Participating Actors | Task providers  |
| Goal  | Report back all incomplete tasks with descriptions that match keywords or that none were found |
| Trigger | User selects the “Search…” button and initiates a search |
| Precondition  | The Task provider knows the keywords they wish to search for and has entered them |
| Postcondition  | If matching tasks are found, show these results to the Task provider   |
| Basic Flow  | 1. User selects system option for “Search”<br>2. User is prompted to enter some keywords<br>3. User pushes ‘Search…’ to finalize their request<br>4. The application lists matching tasks with the status of ‘bidded’ or ‘requested’ or returns ‘None found’ if no results match |  
| Exceptions  | **4.1.00 - Keywords not filled out properly**<br>   1. System Prompts user for search keywords<br>   2. User enters correct query<br>**4.1.01 - No matching results returned from search**<br>   1. System informs user of no match<br>   2. User can enter another query<br>**4.1.02 - No connectivity to pull matches**<br>   1. System informs user to try again later|
<br>

## 4.2 | Return Search Query Results with Details
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ReturnResultsWithDetails  |
| User Story  | [US 04.02.01](../wiki/User-Stories#us-040201) |
| Participating Actors | Task providers  |
| Goal  | All reported search results should include the requester username, title, status, and the lowest bid thus far |
| Trigger | User selects the “Search…” button and initiates a search |
| Precondition  | The task provider has keywords in mind to search for tasks |
| Postcondition  | If matching tasks are found, show these results to the Task provider and include the key data mentioned in the goal |
| Basic Flow  | 1. Search conducted<br>2. System returns all matching results with the key details mentioned in goal or none found, if nothing matched |
| Exceptions  | **4.2.00 - No matching results returned from search**<br>   1. System informs user of no match<br>   2. User can enter another query<br>**4.2.01 - No connectivity to pull matches**<br>   1. System informs user to try again later| |