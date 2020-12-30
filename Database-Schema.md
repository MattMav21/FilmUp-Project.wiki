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

## Movies

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| description | text | not null |
| releaseDate | dateonly |  |
| posterPath | string |  |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 

## Cast

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 

## Reviews

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Genres

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 


## Vaults

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 

## movies_casts

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* 
* 
* 

