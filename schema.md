# Postgres Database Schema

## `users`

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`           	| string    	| not null, indexed, unique 	|
| `email`           	| string    	| not null, indexed, unique 	|
| `firstName`         	| string    	| not null                      |
| `lastName`           	| string    	| not null                 	|
| `house_id`           	| integer   	| not null, foreign_key       	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|

* index on `username, unique: true`
* index on `email, unique: true`

## `house`

| column name       	| data type 	| details               	|
|-------------------	|-----------	|-----------------------	|
| `id`                	| integer   	| not null, primary key 	|
| `user_id`         	| integer       | not null, indexed, foreign_key|
| `name`         	| string 	| not null                  	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`        	| datetime  	| not null              	|


## `posts` (announcements)

| column name       	| data type 	| details               	|
|-------------------	|-----------	|-----------------------	|
| `id`                	| integer   	| not null, primary key 	|
| `user_id`             | integer   	| not null, indexed, foreign_key|
| `body`         	| string 	| not null                  	|
| `is_expired`        	| boolean	| not null                  	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`        	| datetime  	| not null              	|

## `chores`(to-do list)

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `user_id`    	| integer   	| not null, indexed, foreign key 	|
| `house_id`	| integer   	| not null, indexed, foreign key 	|
| `is_done`     | boolean	| not null                       	|
| `body`        | string        | not null                              |
| `created_at` 	| datetime  	| not null                       	|
| `updated_at` 	| datetime  	| not null                       	|

* `user_id` references `users`

## `expenses`

| column name       	| data type 	| details               	|
|-------------------	|-----------	|-----------------------	|
| `id`                	| integer   	| not null, primary key 	|
| `poster_id`           | integer   	| not null, indexed, foreign_key|
| `house_id`            | integer       | not null, foreign_key         |
| `body`         	| string 	| not null                  	|
| `amount`              | float         | not null                      |
| `is_paid`         	| boolean	| not null                  	|
| `person_paid`        	| array	        | not null                  	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`        	| datetime  	| not null              	|                

* `person_paid` is an array shows who paid