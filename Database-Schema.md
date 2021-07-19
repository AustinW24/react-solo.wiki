# Users
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| location | string | not null |
| username | string |  not null, unique|
| email | string | not null, unique |
| hashedPassword | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

***
## Songs
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| userId | integer | not null, FK |
| albumId | integer | allow null FK |
| title | string | not null |
| url | string | not null |
| duration | integer | not null |
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table
*`albumId `references `Albums` table


# Albums
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| title | string | allow null |
| imageUrl | string | not null |
| userId | title | not null FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|


## Comments
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| body | text | not null |
| songId | integer |  not null, FK|
| userId | integer | not null, FK |
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table
*`songId `references `Songs` table

## Likes
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| songId | integer |  not null, FK |
| userId | integer | not null FK |
| albumId | integer | not null, Fk |
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table
*`songId `references `Songs` table
*`albumId `references `Albums` table




