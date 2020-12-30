Schema for PostgresQL using Sequelize ORM

## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| Placeholder | Placeholder | Placeholder |
| Placeholder | Placeholder | Placeholder |
* 
* 
* 

id 	integer 	not null, primary key
username 	string 	not null, indexed, unique
email 	string 	not null, indexed, unique
hashedPassword 	string 	not null
createdAt 	datetime 	not null
updatedAt 	datetime 	not null