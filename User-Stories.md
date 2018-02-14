# User Stories

## Task Basics

### [US 01.01.01](#US0101)
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.

### [US 01.02.01](#US0102)
As a task requester, I want to view a list of my tasks, with their titles and statuses.

### [US 01.03.01](#US0103)
As a task requester, I want to edit the details for any one of my tasks.

### [US 01.04.01](#US0104)
As a task requester, I want to delete a task of mine.

## Task Details

### [US 02.01.01](#US0201)
As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).

### [US 02.02.01](#US0202)
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

Bidded means at least one provider bidded on the task.

## User Profile

### [US 03.01.01](#US0301)
As a user, I want a profile with a unique username and my contact information.

### [US 03.02.01](#US0302)
As a user, I want to edit the contact information in my profile.

### [US 03.03.01](#US0303)
As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

## Searching

### [US 04.01.01](#US0401)
As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.

### [US 04.02.01](#US0402)
As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).

## Task Bidding

### [US 05.01.01](#US0501)
As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.

### [US 05.02.01](#US0502)
As a task provider, I want to view a list of tasks with status: requested or bidded, that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.

### [US 05.03.01](#US0503)
As a task requester, I want to be notified of a bid on my tasks.

### [US 05.04.01](#US0504)
As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.

### [US 05.05.01](#US0505)
As a task requester, I want to view the bids on one of my tasks.

### [US 05.06.01](#US0506)
As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.

### [US 05.07.01](#US0507)
As a task requester, I want to decline a bid on one of my tasks.

## Task Assigned

### [US 06.01.01](#US0601)
As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.

### [US 06.02.01](#US0602)
As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.

## Task Done

### [US 07.01.01](#US0701)
As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.

### [US 07.02.01](#US0702)
As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.

## Offline Behaviour

### [US 08.01.01](#US0801)
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

## Photographs

### [US 09.01.01](#US0901)
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

### [US 09.02.01](#US0902)
As a task requester or provider, I want to view any attached photograph for a task.

### [US 09.03.01](#US0903)
As a sys admin, I want each photograph to be under 65536 bytes in size.

## Geolocation and Maps

### [US 10.01.01](#US1001)
As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.

### [US 10.02.01](#US1002)
As a task requester or provider, I want to view any geo location for a task, on a map.

### [US 10.03.01](#US1003)
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.