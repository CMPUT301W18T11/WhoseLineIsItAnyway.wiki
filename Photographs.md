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
| Related&nbsp;Artifacts | [US02.09.01](../wiki/User-Stories#us-090101) & [US02.09.02](../wiki/User-Stories#us-090201) |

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