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
* unique index on email
* Sequelize hasMany Vaults association
* Sequelize belongsToMany Movies through watched_movies association


## Movies

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| description | text | not null |
| releaseDate | dateonly | not null |
| posterPath | string | not null |
| genreId | integer | not null, foreign key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* index on email
* Sequelize belongsTo Genres association
* Sequelize belongsToMany Vaults through vaults_movies association
* Sequelize belongsToMany Users through watched_movies association


## Watched_Movies

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| content | text | not null |
| userId | integer | not null, foreign key |
| movieId | integer | not null, foreign key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Sequelize belongsTo Users association
* Sequelize belongsTo Movies association


## Genres

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| name | string | not null, unique |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* unique index on name
* Sequelize hasMany Movies association


## Vaults

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| name | string | not null |
| userId | integer | not null, foreign key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Sequelize belongsTo Users association
* Sequelize belongsToMany Movies through vaults_movies association


## Vaults_Movies

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| vaultId | integer | not null, foreign key |
| movieId | integer | not null, foreign key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |


# Bonus
## Reviews
## Cast
## Movies_Casts