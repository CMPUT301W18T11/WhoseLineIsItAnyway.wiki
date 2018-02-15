# Geolocation and Maps
## 10.1. Add Geo Location to Task

|||
| ---------------- | ---------------- |
| Name | TR_AddGeoLocationToTask  |
| User Story  | US.10.01.01 |
| Participating Actors | Task Requester |
| Goal  | Task Requester is able to specify task location on a map on the AddTask(US02.01.01) or EditTask(US 01.03.01) screen|
| Trigger | Task Requester clicks on "Add Location" button on the AddTask or EditTask screen.|
| Precondition  | Task Requester knows their location.|
| Postcondition  |On success the location gets added to the application’s map, and is viewable to other account holders.|
| Basic Flow  | 1. User is a Task Requester.<br> 2. User navigates to Add Task or Edit Task page(for an existing task) from Main Landing page.<br> 3. User clicks on “Add Location” button. <br> 4. User either enters address or marks it on a popup map.<br> 5. User saves edits.|

## 10.2. View Task Geo Location
### User Story
As a task requester or provider, I want to view any geo location for a task, on a map.
|||
| ---------------- | ---------------- |
| Name | ViewTaskGeolocation  |
| User Story  | US.10.02.01 |
| Participating Actors | Task Requester, Task Provider |
| Goal  | User is able to view the location of a task(on a map) from the Task Details page|
| Trigger | Task Requester clicks on "View Location" button on the ViewTask screen.|
| Precondition  | 1. User is either a Task Provider or Task Requestor.<br> 2. Given task has location specified.|
| Postcondition  |On success application map pops up showing the location of the task on the map.|
| Basic Flow  | 1. User is a Task Requester or Provider.<br> 2. User navigates to ViewTask screen(for an existing task) from Main Landing page.<br> 3. User clicks on "View Location" <br> 4. Map pops up with the location pinned on the map.|

## 10.3. Show Map with Tasks
### User Story
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.