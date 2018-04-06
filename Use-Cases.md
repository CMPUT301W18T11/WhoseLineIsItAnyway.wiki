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
| Notes | <ul><li>Task title length must allow a minimum of 30 characters.</li><li>Task Description must allow min 300 chars</li></ul> |
| Related&nbsp;Artifacts | [US 01.01.01](../wiki/User-Stories#us-010101)<br>[CC 01.01.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=951155) |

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
| Exceptions  | **(1.3.1.00)** The inputted parameters represent a duplicate of another task in Task Requester's list of tasks:<ol><li>System informs Task Requester such a task already exists.</li><li>System prompts Task Requester to fix the input.</li><li>Task Requester cancels the operation or submits fixed input and System evaluates the fixed input.</li></ol>**(1.3.1.01)** One or more inputted parameters are invalid:<ol><li>System informs Task Requester the input is invalid.</li><li>System prompts Task Requester to fix the input.</li><li>Task Requester fixes the input.</li><li>System adds the task too Task Requester's list of tasks.</li></ol>**(1.3.1.02)** A server connection cannot be established:<ol><li>System informs Task Requester his or her list of tasks will be made available the next time a server connection is established.</li></ol>**(1.3.1.02)** TR attempts to edit a bidded task<ol><li>TR is informed by system this is not possible since the task has been bidded on.</li></ol> |
| Notes | <ul><li>Task title length must allow a minimum of 30 characters.</li><li>Task Description must allow min 300 chars</li></ul> |
| Related&nbsp;Artifacts | [US 01.03.01](../wiki/User-Stories#us-010301)<br>[CC 01.03.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=951441#p2512802)<br>[CC 01.01.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=951155) |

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
| Notes | The customer has indicated the following are additionally permitted: <ol><li>Done tasks may be deleted.</li><li>Assigned tasks may be deleted.</li><li>Bidded tasks may be deleted.</li></ol> |
| Related&nbsp;Artifacts | [US 01.04.01](../wiki/User-Stories#us-010401)<br>[CC 01.04.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=955105)<br>[CC 01.04.02](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=968912) |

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
## 3.1.1. Create User
| Title | Description |
| :---- | :---------- |
| Name | CreateUser |
| Participating&nbsp;Actors | User |
| Goal | To provide User with a profile consisting of a unique username and contact information. |
| Trigger | Create a new user. |
| Precondition | User wants to use the application. |
| Postcondition | User has a profile and is able to use the application as a result. |
| Basic&nbsp;Flow | <ol><li>User selects to create an account.</li><li>User enters a unique username and contact information.</li><li>System creates an account for User.</li></ol> |
| Exceptions | **(3.1.1.00)** The chosen username is already in use:<ol><li>System informs User the chosen username is taken.</li><li>System prompts User to input a different username.</li><li>User inputs different username.</li></ol>**(3.1.1.01)** Required information is missing:<ol><li>System prompts User to fill in missing required information.</li><li>User fills in missing information.</li></ol>**(3.1.1.02)** Inputted information is invalid:<ol><li>System prompts User to fix inputted information.</li><li>User fixes inputted information.</li></ol> |
| Notes | <ul><li>Username must allow a minimum length of 8 characters.</li></ul> |
| Related&nbsp;Artifacts | [US03.01.01](../wiki/User-Stories#us-030101)<br>[CC 03.01.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=951534)|

## 3.2.1. Edit User Profile
| Title | Description |
| :---- | :---------- |
| Name | EditUserProfile |
| Participating&nbsp;Actors | User |
| Goal | To update information about oneself. |
| Trigger | User clicks "Edit" button on his or her own profile details screen. |
| Precondition | User has changes to make. |
| Postcondition | User's profile is updated to reflect the changes made. |
| Basic&nbsp;Flow | <ol><li>User clicks "Edit" button on his or her own profile details screen.</li><li>System displays edit profile screen with User's current details.</li><li>User makes changes as desired</li><li>User clicks the "Save" button</li><li>System updates User's details and returns to User's profile details screen.</li> |
| Exceptions | **(3.2.1.00)** Required information is missing:<ol><li>System prompts User to fill in missing required information.</li><li>User fills in missing information.</li></ol>**(3.2.1.01)** Inputted information is invalid:<ol><li>System prompts User to fix inputted information.</li><li>User fixes inputted information.</li></ol> |
| Related&nbsp;Artifacts | [US03.02.01](../wiki/User-Stories#us-030201) |

## 3.3.1. View User Profile
| Title | Description |
| :---- | :---------- |
| Name | ViewUserProfile |
| Participating&nbsp;Actors | User |
| Goal | To display details about a given user. |
| Trigger | Click on a displayed username or a "View Your Profile" button. |
| Precondition | The user exists. |
| Postcondition | Details about the selected user are displayed.  |
| Basic&nbsp;Flow | <ol><li>User clicks on a displayed username or the "View Your Profile" button.</li><li>System displays the profile details screen for the relevant user.</li></ol> |
Exceptions | **(3.3.1.00)** A server connection cannot be established:<ol><li>System informs User his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US03.03.01](../wiki/User-Stories#us-030301) |

# 4. Searching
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

# 5. Task Bidding
## 5.1. Bid On a Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | BidOnTask |
| Participating Actors | Task Provider |
| Goal  | Make a bid on a task |
| Trigger | Task Provider selects a task and chooses the 'bid' option. |
| Precondition  | Task Provider knows what task they wish to bid on. |
| Postcondition  | Task Provider has placed bid on a task. |
| Basic Flow  | 1. TP is provided a list of open tasks<br>2. TP selects a task they would like to bid for<br>3. TP makes a bid<br>4. System updates with new information|
| Exceptions | **(5.1.00) - Invalid Bid Amount**<br> 1. TP is prompted that the value they entered for the bid is invalid. <br>2. TP fixes their bid | 
|Notes | <ul><li>Successive bids on the same task by a user should overwrite earlier bids by the same user</li></ul> |
| Related&nbsp;Artifacts | [US05.01.01](../wiki/User-Stories#us-050101)<br>[CC 05.01.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=974846) |

## 5.2. View List of Requested and Bid On Tasks
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ViewListOfRequestedAndBiddedTasks |
| Participating Actors | Task Provider |
| Goal  | Task provider is shown a list of requested or bidders on tasks with associated information. |
| Trigger | User selects 'View Tasks' option. |
| Precondition  | User wishes to view a list of their requested and bid upon tasks. |
| Postcondition  | User is shown of their requested and bid upon tasks. |
| Basic Flow  | 1. TP selects to view tasks<br>2. A list of tasks is shown, which can be filtered by status<br>3. The TP selects Requested/Bidded Status filter<br>4. All tasks with requested/bidded are displayed by the system |
| Related&nbsp;Artifacts | [US05.02.01](../wiki/User-Stories#us-050201) |

## 5.3. Notified of Bid on Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | NotifiedOfBidOnRequestedTask |
| Participating Actors | Task Requester, Task Provider. |
| Goal  | Task requester is notified when a bid is made on their task. |
| Trigger | Task Provider makes a bid on the Task Requester's task. |
| Precondition  | Task requester has listed a task; Task Provider makes a bid on the task requester's task. |
| Postcondition  | Task Requester is notified that their task has been bid on. |
| Basic Flow  | 1. TP bids on a task listed by the TR<br>2. TR gets a notification that their task has been bid on<br>3. System offers to take them to the task information |
| Notes | <ul><li>Within-activity notifications (ex. Toasts) are acceptable for this purpose.</li></ul>
| Related&nbsp;Artifacts | [US05.03.01](../wiki/User-Stories#us-050301)<br>[CC 05.03.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=976333#p2584630) |

## 5.4. Requestor View Requested Tasks With Bids
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ViewRequestedTasksWithBids |
| Participating Actors | Task Requestor |
| Goal  | Task requestor is shown a list of tasks with status bidded. |
| Trigger | Task Requester filters tasks by status |
| Precondition  | Task requestor wants to view a list of their tasks that have at least one bid |
| Postcondition  | Task requestor is shown a list of their tasks with at least one bid |
| Basic Flow  | 1. TR selects the appropriate filter for listed tasks<br>2. The list is updated by system to show only those tasks matching 'Requested' and 'Bidded' statuses<br>3. TR can select one to see further details or modify it |
| Related&nbsp;Artifacts | [US05.04.01](../wiki/User-Stories#us-050401) |

## 5.5. View Bids On a Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ViewBidsOnRequestedTask |
| Participating Actors | Task Requestor |
| Goal  | Task requestor is shown the bids on a specific task. |
| Trigger | Task requester chooses 'View Bids' option. |
| Precondition  | Task requester wants to see a list of bids on a specific task. |
| Postcondition  | Task requester is shown a list of bids on a specific task. |
| Basic Flow  | 1. TR selects a requested task with bids from list<br>2. The task selected displays full summary including any bids placed on it  |
| Related&nbsp;Artifacts | [US05.05.01](../wiki/User-Stories#us-050501) |

## 5.6. Accept Bid on Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | AcceptBidOnRequestedTask |
| Participating Actors | Task Requestor |
| Goal  | Task requestor accepts a bid on one of their tasks. |
| Trigger | Task requestor selects 'Accept Bid' option. |
| Precondition  | Task requestor knows which bid they would like to accept. |
| Postcondition  | The bid is accepted. |
| Basic Flow  | 1. TR selects the task they wish to accept a bid for<br>2. The task summary displays<br>3. The TR is given an option to accept a bid on the task shown<br>4. TR selects bid; system updates to reflect information |
| Exceptions | **(5.6.00) - Task Already Accepted**<br>1. TR is notified that the a bid has already been accepted for the task |
| Related&nbsp;Artifacts | [US05.06.01](../wiki/User-Stories#us-050601) |

## 5.7. Decline a Bid On a Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | DeclineBidOnRequestedTask |
| Participating Actors | Task Requestor |
| Goal  | Task requestor would like to decline a bid on one of their tasks. |
| Trigger | Task requestor selects 'Decline Bid' |
| Precondition  | Task requestor knows that they want to decline a bid on a task. |
| Postcondition  | The bid on the task is declined. |
| Basic Flow  | 1. On a selected task, the TR selects a bid on the task<br>2. The TR selects 'Decline bid'<br>3. Submitted bid is dropped, system updates to reflect information |
| Exceptions | **(5.7.00) - Task Already Done** <br>1. TR is notified that they cannot decline a task that has already been completed |
| Related&nbsp;Artifacts | [US05.07.01](../wiki/User-Stories#us-050701) |

# 6. Task Assigned
## 6.1 Provider Display Assigned Task Summary
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ProviderShowAssignedWithProperties |
| Participating Actors | Task provider |
| Goal  | View assigned tasks with important properties displayed to the provider fulfilling them |
| Trigger | Provider selects a task from mini-summary list of tasks assigned to them |
| Precondition  | There are tasks assigned to the provider for them to view |
| Postcondition  | Show the detailed summary of the selected task to user |
| Basic Flow  | 1. Provider selects a task from the mini summary<br>2. A new window shows<br>3. The system displays the full summary of the task to the user |
| Related&nbsp;Artifacts | [US 06.01.01](../wiki/User-Stories#us-060101) |

## 6.2 Requester Display Assigned Task Summary
| **Title** | **Description** |
| ------------- | ------------- |
| Name |  RequesterShowAssignedWithProperties |
| Participating Actors | Task requester |
| Goal  | View assigned tasks with important properties displayed to the requester outsourcing them |
| Trigger | Requester selects a task from mini-summary list of tasks they've assigned |
| Precondition  | There are tasks assigned to the provider for them to view |
| Postcondition  | Show the detailed summary of the selected task to user |
| Basic Flow  | 1. Provider selects a task from the mini summary<br>2. A new window shows<br>3. The system displays the full summary of the task to the user  |
| Related&nbsp;Artifacts | [US 06.02.01](../wiki/User-Stories#us-060201) |

# 7. Task Done
## 7.1. Change Task Status to Done On Completion
| Title                | Description  |
| :------------------- | :----------- |
| Name | SetTaskDoneOnCompletion |
| Participating Actors | Task Requester |
| Goal | Upon completing a task, set its status to done |
| Trigger | Task requester selects a task and clicks to set it as finished. |
| Precondition | There are available tasks; the requester knows which one to select; the task has been completed; task not already completed |
| Postcondition | The task is updated by the system to show its status as Done |
| Basic Flow | 1. Task is selected by the task requester from a list<br>2. The task requester clicks a button to set the selected task as done<br>3. System updates the record to show a status of completed<br>4. All users see updated status 'Done' on the task |
| Exceptions  | **7.1.00 - Task is already set done** <br> 1. User is notified that the task is already set to done |
| Related&nbsp;Artifacts | [US 07.01.01](../wiki/User-Stories#us-070101) |

## 7.2. Change Assigned Task Status to 'Requested' When It Is Not Completed
| Title                | Description  |
| :------------------- | :----------- |
| Name | SetAssignedTaskStatusRequested |
| Participating Actors | Task Requester |
| Goal | Set a task's status as 'requested' when it is incomplete following 'assigned' status |
| Trigger | Task requester selects a task and clicks to set it as requested. |
| Precondition | There are available tasks; the requester knows which one to select; the task has been assigned; task status is not already set to 'requested' |
| Postcondition | The task is updated by the system to show its status as 'requested' |
| Basic Flow | 1. Task is selected by the task requester from a list<br>2. The task requester clicks a button to set the selected task as requested<br>3. System updates the record to show a status of 'requested'<br>4. All users see updated status 'Requested' on the task |
| Exceptions  | **7.2.00 - Task has not been assigned**<br> 1. TR notified that the task has not been set to assigned <br> **7.2.01 - Task already marked as 'requested'** <br> 1. TR is notified that the task has already been marked as requested |
| Related&nbsp;Artifacts | [US 07.02.01](../wiki/User-Stories#us-070201) |

# 8. Offline Behaviour
## 8.1. Add Tasks Offline/Sync Tasks when Online
| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | TR_AddEditOffline  |
| Participating Actors | Task Requester |
| Goal  | Task Requester adds a new task or edits existing task while offline; changes synchronize once connectivity is regained.|
| Trigger | 1. Task Requester clicks "Add Task" button while offline.<br> 2. OR Task Requester clicks on existing task from list, while offline.|
| Precondition  | 1. Task Requester has a title and description for the task, or knows the edits they wish to make(and the edits are valid), and is offline. |
| Postcondition  | 1. (If Add Task was clicked)A new task is added to Task Requester's tasks list, with initial status: requested; changes take place automatically once connectivity is established. <br> 2. (If existing task was clicked) Edits are successfully logged.Changes take place once connectivity is regained. |
| Basic Flow  | 1. System prompts Task Requester to enter task title and description.<br> 2. Task Requester enters task title and description.<br> 3. System adds the task to Task Requester's tasks list while offline. <br> 4. Once system connects to serve, system synchronizes changes.|
| Exceptions  | **8.1.00 - The task to add is a duplicate**<br>1. System informs user of duplicate<br>2. TR cancels or changes the entry to save<br>**8.1.01 - Task incorrectly filled out**<br>1. User is prompted with options to fix input<br>2. TR fixes input<br>3. The task is saved<br>**8.1.02 - Intervening Bid in Task Sync**<br>1. User is informed that a bid was placed during offline edits<br>2. System gives the bid priority<br>3. TR informed that a bid has been placed during offline editing<br>4. TR edits are cancelled  |
| Related&nbsp;Artifacts | [US 08.01.01](../wiki/User-Stories#us-080101)<br>[CC 08.01.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=954028#p2522726) |

# 9. Photographs
## 9.1. Attach Photo
| Title  | Description |
| ------------- | ------------- |
| Name | AttachPhoto  |
| Participating Actors | Task Requester  |
| Goal  | Task Requester attaches photo to the task  |
| Trigger | Task Requester chooses the Add Photo option  |
| Precondition  | Task is created and Task Requester has a photo to attach  |
| Postcondition  | On success, photo is added as a viewable detail to the task  |
| Basic Flow  | 1. System prompts Task Requester to Choose a photo <br>2. Task Requester is shown his/her photos <br>3. Task Requester browses and chooses photo <br>4. Selected photo is added to task viewable details  |
| Execeptions | **9.1.00 Photo size is over 65535 bytes**<br>1. System displays error<br>2. System returns to upload window |
| Notes | <ul><li>Multiple photos are allowed. The limit is individual</li><li>Minimum limit of attached photos is 10</li></ul> |
| Related&nbsp;Artifacts | [US02.09.01](../wiki/User-Stories#us-090101) & [US02.09.02](../wiki/User-Stories#us-090201)<br>[CC 09.01.00](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=976839#p2584636)<br>[CC 09.01.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=982275#p2598177) |

## 9.2. View Task Photo
| Title  | Description |
| ------------- | ------------- |
| Name | ViewTaskPhoto  |
| Participating Actors | Task Requester or Task Provider  |
| Goal  | Actor views a task's attached photo  |
| Trigger | Actor chooses the View Photo option  |
| Precondition  | Actor is currently viewing the task's profile  |
| Postcondition  | On success, the task's photo is displayed  |
| Basic Flow  | 1. System shows photo |
| Related&nbsp;Artifacts | [US02.09.03](../wiki/User-Stories#us-090301) |

# 10. Geolocation and Maps
## 10.1. Add Geo Location to Task

| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | TR_AddGeoLocationToTask  |
| Participating Actors | Task Requester |
| Goal  | Task Requester is able to specify task location on a map on the AddTask(US02.01.01) or EditTask(US 01.03.01) screen|
| Trigger | Task Requester clicks on "Add Location" button on the AddTask or EditTask screen.|
| Precondition  | Task Requester knows their location.|
| Postcondition  |On success the location gets added to the application’s map, and is viewable to other account holders.|
| Basic Flow  | 1. TR navigates to Add Task or Edit Task page(for an existing task) from Main Landing page.<br> 2. TR clicks on “Add Location” button. <br> 3. TR either enters address or marks it on a popup map.<br> 4. TR saves edits.|
| Notes | <ul><li>Location is not a mandatory entry</li><li>Point-on-Map is fine, addresses not required.</li></ul> |
| Related&nbsp;Artifacts | [US 10.01.01](../wiki/User-Stories#us-100101)<br>[CC 10.01.01](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=977645#p2584986)<br>[CC 10.01.02](https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=976839#p2584636) |

## 10.2. View Task Geo Location
| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | ViewTaskGeolocation  |
| Participating Actors | Task Requester, Task Provider |
| Goal  | User is able to view the location of a task(on a map) from the Task Details page|
| Trigger | Task Requester clicks on "View Location" button on the ViewTask screen.|
| Precondition  | 1. User is either a Task Provider or Task Requestor.<br> 2. Given task has location specified.|
| Postcondition  |On success application map pops up showing the location of the task on the map.|
| Basic Flow  | 1. User is a Task Requester or Provider.<br> 2. User navigates to ViewTask screen(for an existing task) from Main Landing page.<br> 3. User clicks on "View Location" <br> 4. Map pops up with the location pinned on the map.|
| Exceptions | **10.2.00 - NoTaskLocation**<br> 1. User is  notified that the task doesn't have a location |
| Related&nbsp;Artifacts | [US.10.02.01](../wiki/User-Stories#us-100201) |

## 10.3. Show Map with Tasks
| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | ViewTaskGeolocation  |
| Participating Actors | Task Provider |
| Goal  | see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of user's current location |
| Trigger | User selects 'Show nearby tasks' option |
| Precondition  | User wishes to view nearby tasks |
| Postcondition  | User is shown a map view with tasks marked on it |
| Basic Flow  | 1. TP selects show nearby tasks option <br> 2. System looks up tasks that are near to the TP <br> 3. Map is displayed to the user. |
| Related&nbsp;Artifacts | [US.10.03.01](../wiki/User-Stories#us-100301) |