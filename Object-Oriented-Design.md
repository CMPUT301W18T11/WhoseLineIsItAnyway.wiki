# Current Version

Version 3.0 (2018-04-08)
[![images/design_2018-04-09.png](images/design_2018-04-09.png)](images/design_2018-04-09.png)

Version 1.2 (2018-03-17)
[![images/design_2018-03-19.png](images/design_2018-03-19.png)](images/design_2018-03-19.png)

# Previous Versions

<details>
  <summary>Version 1.2 (2018-03-19)</summary>

[![images/design_2018-03-19.png](images/design_2018-03-19.png)](images/design_2018-03-19.png)

</details>

<details>
  <summary>Version 1.1 (2018-03-17)</summary>

[![images/design_2018-03-17.png](images/design_2018-03-17.png)](images/design_2018-03-17.png)

</details>

<details>
  <summary>Version 1.1 (2018-03-17)</summary>

[![images/design_2018-03-17.png](images/design_2018-03-17.png)](images/design_2018-03-17.png)

</details>

<details>

  <summary>Version 1.0 (2018-02-26)</summary>

[![images/design_02-26-2018.png](images/design_02-26-2018.png)](images/design_02-26-2018.png)

</details>

# Model Class Relationships

### Aggregations & Compositions
* The User class has one PhoneNumber and one EmailAddress.
* A User may have multiple Tasks and/or Bids.
* A User has one RatingCollector for collecting and managing the User's ratings.
* A RatingCollector may have multiple Ratings.
* A DataSourceManager has two DataSources for managing local and remote data.
* A DataSourceManager has a single ArrayDiff to ease the synchronization of local and remote data.
* Each Task has a TaskStatus to represent the current state of the Task
* A TextValidator returns TextValidatorResults to define the validation of the input text.

### Interface Implementations
* All Model classes which need to be passed through intents implement Serializable.
* User, Task, and Bid all implement the Elastic interface. This gives them a mutable elasticId field.
*  User, Task, and Bid all implement the Detailed interface. This defines the methods for switching to a detail activity which displays details about the User, Task, or Bid. 
* RemoteDataSource, LocalDataSource, and MockDataSource implement DataSource. This defines the methods for getting, adding, and removing User, Task, or Bid objects.