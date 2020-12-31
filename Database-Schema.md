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
* //unique index on username PLACEHOLDER
* //unique index on email PLACEHOLDER
* //Sequelize hasMany Chirps association PLACEHOLDER
* //Sequelize hasMany Likes association PLACEHOLDER
* //Sequelize belongsToMany Chirps through Likes as LikedChirps association PLACEHOLDER


## Movies

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| description | text | not null |
| releaseDate | dateonly |  |
| posterPath | string |  |
| genreId | integer | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Reviews

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| content | text | not null |
| movieId | integer | not null |
| userId | integer | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Genres

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| name | string | not null, unique |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Vaults

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| userId | integer | not null |
| movieId | integer | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Watched_Movies

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| userId | integer | not null |
| movieId | integer | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Cast

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| name | string | not null |
| picturePath | string |  |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Movies_Casts

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| movieId | integer | not null |
| castId | integer | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 