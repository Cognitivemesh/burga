## Burga data model schema
We have create a set of boilerplate DML and DDL for creating daily, weekly and monthly scrum team capacity planning views by story points, by hours and working days. 


### Increment

The increment table stores the different increments within the team. 



### Role
This table Stores the different roles within the team. For instance, it could be used for storing the following sample Data:


| RoleID |	RoleName |
|:----|:-----|
|1|	Functional Consultant|
|2|	Developer|
|3|	Scrum Master|

### User

* UserID: It is identifier which has a primary key.
* FirstName Text NOT NULL,
* LastName Test NOT NULL,
* User created at Data no null
* Create a foreign key.

### Sprint

### Calendar

### Non-working days

### Story

### StoryAssignment

### Capacity


