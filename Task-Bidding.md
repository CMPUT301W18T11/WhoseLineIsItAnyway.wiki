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
| Exceptions | **5.1.00 - Invalid Bid Amount**<br> 1. TP is prompted that the value they entered for the bid is invalid. <br>2. TP fixes their bid |
| Related&nbsp;Artifacts | [US05.01.01](../wiki/User-Stories#us-050101) |

## 5.2. View List of Requested and Bid On Tasks
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ViewListOfRequestedAndBiddedTasks |
| User Story  | [US05.02.01](../wiki/User-Stories#us-050201) |
| Participating Actors | Task Provider |
| Goal  | Task provider is shown a list of requested or bidders on tasks with associated information. |
| Trigger | User selects 'View Tasks' option. |
| Precondition  | User wishes to view a list of their requested and bid upon tasks. |
| Postcondition  | User is shown of their requested and bid upon tasks. |
| Basic Flow  | 1. TP selects to view tasks<br>2. A list of tasks is shown, which can be filtered by status<br>3. The TP selects Requested/Bidded Status filter<br>4. All tasks with requested/bidded are displayed by the system |
| Related&nbsp;Artifacts |  |

## 5.3. Notified of Bid on Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | NotifiedOfBidOnRequestedTask |
| User Story  | [US05.03.01](../wiki/User-Stories#us-050301) |
| Participating Actors | Task Requester, Task Provider. |
| Goal  | Task requester is notified when a bid is made on their task. |
| Trigger | Task Provider makes a bid on the Task Requester's task. |
| Precondition  | Task requester has listed a task; Task Provider makes a bid on the task requester's task. |
| Postcondition  | Task Requester is notified that their task has been bid on. |
| Basic Flow  | 1. TP bids on a task listed by the TR<br>2. TR gets a notification that their task has been bid on<br>3. System offers to take them to the task information |
| Related&nbsp;Artifacts |  |

## 5.4. Requestor View Requested Tasks With Bids
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ViewRequestedTasksWithBids |
| User Story  | [US05.04.01](../wiki/User-Stories#us-050401) |
| Participating Actors | Task Requestor |
| Goal  | Task requestor is shown a list of tasks with status bidded. |
| Trigger | Task Requester filters tasks by status |
| Precondition  | Task requestor wants to view a list of their tasks that have at least one bid |
| Postcondition  | Task requestor is shown a list of their tasks with at least one bid |
| Basic Flow  | 1. TR selects the appropriate filter for listed tasks<br>2. The list is updated by system to show only those tasks matching 'Requested' and 'Bidded' statuses<br>3. TR can select one to see further details or modify it |
| Related&nbsp;Artifacts |  |

## 5.5. View Bids On a Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | ViewBidsOnRequestedTask |
| User Story  | [US05.05.01](../wiki/User-Stories#us-050501) |
| Participating Actors | Task Requestor |
| Goal  | Task requestor is shown the bids on a specific task. |
| Trigger | Task requester chooses 'View Bids' option. |
| Precondition  | Task requester wants to see a list of bids on a specific task. |
| Postcondition  | Task requester is shown a list of bids on a specific task. |
| Basic Flow  | 1. TR selects a requested task with bids from list<br>2. The task selected displays full summary including any bids placed on it  |
| Related&nbsp;Artifacts |  |

## 5.6. Accept Bid on Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | AcceptBidOnRequestedTask |
| User Story  | [US05.06.01](../wiki/User-Stories#us-050601) |
| Participating Actors | Task Requestor |
| Goal  | Task requestor accepts a bid on one of their tasks. |
| Trigger | Task requestor selects 'Accept Bid' option. |
| Precondition  | Task requestor knows which bid they would like to accept. |
| Postcondition  | The bid is accepted. |
| Basic Flow  | 1. TR selects the task they wish to accept a bid for<br>2. The task summary displays<br>3. The TR is given an option to accept a bid on the task shown<br>4. TR selects bid; system updates to reflect information |
| Exceptions | **5.6.00 - Task Already Accepted**<br>1. TR is notified that the a bid has already been accepted for the task |
| Related&nbsp;Artifacts |  |

## 5.7. Decline a Bid On a Requested Task
| **Title** | **Description** |
| ------------- | ------------- |
| Name | DeclineBidOnRequestedTask |
| User Story  | [US05.07.01](../wiki/User-Stories#us-050701) |
| Participating Actors | Task Requestor |
| Goal  | Task requestor would like to decline a bid on one of their tasks. |
| Trigger | Task requestor selects 'Decline Bid' |
| Precondition  | Task requestor knows that they want to decline a bid on a task. |
| Postcondition  | The bid on the task is declined. |
| Basic Flow  | 1. On a selected task, the TR selects a bid on the task<br>2. The TR selects 'Decline bid'<br>3. Submitted bid is dropped, system updates to reflect information |
| Exceptions | **5.7.00 - Task Already Done** <br>1. TR is notified that they cannot decline a task that has already been completed |
| Related&nbsp;Artifacts |  |