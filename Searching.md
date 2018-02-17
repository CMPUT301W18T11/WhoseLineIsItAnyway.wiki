## 4.1.1 Task Keyword Search
| Title | Description |
| :---- | :---------- |
| Name | TaskKeywordSearch |
| Participating&nbsp;Actors | Task Provider |
| Goal | To display any unfinished tasks with descriptions containing the provided keywords. |
| Trigger | Task Provider selects the “Search…” button and initiates a search. |
| Precondition | Task Provider knows the keywords they wish to search for and has entered them. |
| Postcondition | If matching tasks are found, show these results to Task Provider. |
| Basic&nbsp;Flow | <ol><li>Task Provider selects system option for "Search".</li><li>System prompts Task Provider to enter some keywords.</li><li>Task Provider submits his or her search query.</li><li>System lists any tasks that are relevant to the query and have the status of "bidded" or "requested". |
| Exceptions | **(4.1.00)** Keywords not filled out properly:<ol><li>System Prompts user for search keywords</li><li>User enters correct query.</li></ol>**(4.1.01)** No matching results returned from search.<ol><li>System informs user of no match.</li><li>User can enter another query.</li></ol>**(4.1.02)** A server connection cannot be established:<ol><li>System informs Task Requester his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US 04.01.01](../wiki/User-Stories#us-040101)<br>[US 04.02.01](../wiki/User-Stories#us-040201) |
