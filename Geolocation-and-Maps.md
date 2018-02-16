## 10.1. Add Geo Location to Task

| **Title** | **Description** |
| ---------------- | ---------------- |
| Name | TR_AddGeoLocationToTask  |
| Participating Actors | Task Requester |
| Goal  | Task Requester is able to specify task location on a map on the AddTask(US02.01.01) or EditTask(US 01.03.01) screen|
| Trigger | Task Requester clicks on "Add Location" button on the AddTask or EditTask screen.|
| Precondition  | Task Requester knows their location.|
| Postcondition  |On success the location gets added to the application’s map, and is viewable to other account holders.|
| Basic Flow  | 1. User is a Task Requester.<br> 2. User navigates to Add Task or Edit Task page(for an existing task) from Main Landing page.<br> 3. User clicks on “Add Location” button. <br> 4. User either enters address or marks it on a popup map.<br> 5. User saves edits.|
| Related&nbsp;Artifacts | [US.10.01.01](../wiki/User-Stories#us-100101) |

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
| Basic Flow  | 1. User selects show nearby tasks option <br> 2. System looks up tasks that are near to the user<br> 3. Map is displayed to the user. |
| Related&nbsp;Artifacts | [US.10.03.01](../wiki/User-Stories#us-100301) |