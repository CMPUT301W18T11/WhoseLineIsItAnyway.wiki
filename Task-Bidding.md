# Task Bidding
## 5.1. Bid On a Task
### User Story

| Title  | Description |
| ------------- | ------------- |
| Name | BidOnTask |
| User Story  | As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount. |
| Participating Actors | Task Provider |
| Goal  | Make a bid on a task |
| Trigger | Task Provider chooses the 'bid' option. |
| Precondition  | Task Provider knows what task they wish to bid on. |
| Postcondition  | Task Provider has placed bid on a task. |
| Basic Flow  | ... |

## 5.2. View List of Requested and Bid On Tasks
### User Story
| Title  | Description |
| ------------- | ------------- |
| Name | ViewListOfRequestedAndBiddedTasks |
| User Story  | As a task provider, I want to view a list of tasks with status: requested or bidded, that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid. |
| Participating Actors | Task Provider |
| Goal  | Task provider is shown a list of requested or bidder on tasks with associated information. |
| Trigger | User selects 'View Tasks' option. |
| Precondition  | User wishes to view a list of their requested and bid upon tasks. |
| Postcondition  | User is shown of their requested and bid upon tasks. |
| Basic Flow  | ... |

## 5.3. Notified of Bid on Requested Task
### User Story
| Title  | Description |
| ------------- | ------------- |
| Name | NotifiedOfBidOnRequestedTask |
| User Story  | As a task requester, I want to be notified of a bid on my tasks. |
| Participating Actors | Task Requester, Task Provider. |
| Goal  | Task requester is notified when a bid is made on their task. |
| Trigger | Task Provider makes a bid on the Task Requester's task. |
| Precondition  | Task Provider makes a bit on the task requester's task. |
| Postcondition  | Task Requester is notified that their task has been bid on. |
| Basic Flow  | ... |

## 5.4. Requestor View Requested Tasks With Bids
### User Story
As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.
| Title  | Description |
| ------------- | ------------- |
| Name | ViewRequestedTasksWithBids |
| User Story  | As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids. |
| Participating Actors | Task Requestor |
| Goal  | Task requestor is shown a list of tasks with status bidded. |
| Trigger | Task Requestor |
| Precondition  | Task requestor wants to view a list of their tasks that have at least one bid |
| Postcondition  | Task requestor is shown a list of their tasks with at least one bid |
| Basic Flow  | ... |

## 5.5. View Bids On a Requested Task
### User Story
| Title  | Description |
| ------------- | ------------- |
| Name | ViewBidsOnRequestedTask |
| User Story  | As a task requester, I want to view the bids on one of my tasks. |
| Participating Actors | Task Requestor |
| Goal  | Task requestor is shown the bids on a specific task. |
| Trigger | Task requester chooses 'View Bids' option. |
| Precondition  | Task requestor wants to see a list of bids on a specific task. |
| Postcondition  | Task requestor is shown a list of bids on a specific task. |
| Basic Flow  | ... |

## 5.6. Accept Bid on Requested Task
### User Story
As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.
| Title  | Description |
| ------------- | ------------- |
| Name | AcceptBidOnRequestedTask |
| User Story  | As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task. |
| Participating Actors | Task Requestor |
| Goal  | Task requestor accepts a bid on one of their tasks. |
| Trigger | Task requestor selects 'Accept Bid' option. |
| Precondition  | Task requestor knows which bid they would like to accept. |
| Postcondition  | The bid is accepted. |
| Basic Flow  | ... |

## 5.7. Decline a Bid On a Requested Task
### User Story
| Title  | Description |
| ------------- | ------------- |
| Name | DeclineBidOnRequestedTask |
| User Story  | As a task requester, I want to decline a bid on one of my tasks. |
| Participating Actors | Task Requestor |
| Goal  | Task requestor would like to decline a bid on one of their tasks. |
| Trigger | Task requestor selects 'Decline Bid' |
| Precondition  | Task requestor knows that they want to decline a bid on a task. |
| Postcondition  | The bid on the task is declined. |
| Basic Flow  | ... |