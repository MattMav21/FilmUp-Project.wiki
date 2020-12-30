Schema for PostgresQL using Sequelize ORM

## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| hashedPassword | string | not null |
| firstName | string | not null |
| lastName | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 

