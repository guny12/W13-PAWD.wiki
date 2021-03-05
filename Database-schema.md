[DrawSQL Diagram](https://drawsql.app/n-a-41/diagrams/remember-the-milk#)

## `Users`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| firstName | varchar(50) | not null |
| lastName | varchar(50) | not null |
| email | varchar(75) | not null, unique |
| hashedPassword | varchar | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Projects`
| column name | data type | details |
| :- | :- | :- |
| name | varchar(100) | not null |
| projectOwnerId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| assignedStaffId | integer | not null, foreign key references `Users` (many-to-many relationship) |
| progress | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

## `ProjectsJoins`
| column name | data type | details |
| :- | :- | :- |
| projectId | varchar(25) | not null, foreign key references `Projects` | 
| userId | integer | not null, foreign key references `Users` |
| createdAt | date | not null |
| updatedAt | date | not null |

## `UsersJoins`
| column name | data type | details |
| :- | :- | :- |
| userId | integer | not null, foreign key references `Users` |
| contactId | integer | not null, foreign key references `Users` |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Tasks`
| column name | data type | details |
| :- | :- | :- |
| name | varchar(100) | not null |
| startDate | date |  |
| dueDate | date |  |
| priority | integer |  |
| inProgress | boolean |  |
| projectId | integer | not null, foreign key references `Lists` (many-to-one relationship) |
| assignedStaffId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Notes`
| column name | data type | details
| :- | :- | :- |
| id | int | not null, primary key |
| content | text | 
| taskId | integer | not null, foreign key references `Tasks` (many-to-one relationship) |
| ownerId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `TasksJoins`
| column name | data type | details |
| :- | :- | :- |
| userId | integer | not null, foreign key references `Users` |
| taskId | integer | not null, foreign key references `Tasks` |
| createdAt | date | not null |
| updatedAt | date | not null |
