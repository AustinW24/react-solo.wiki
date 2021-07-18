# Users
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| location | string | not null |
| username | string |  not null, unique|
| hashedPassword | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

***
## Posts
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| title | string | not null |
| content | object |  not null|
| duration | integer | not null |
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table

# Soundbar
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| commentId | string | allow null |
| duration | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|


## Comments
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| postId | integer |  not null|
| duration | integer | not null |
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table
*`postId `references `Posts` table

## Playlist
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| userId | integer |  not null, FK |
| postId | integer | not null, FK |
| createdAt| datetime| not null |
| updatedAt| datetime| not null |

*`userId `references `Users` table
*`postId `references `Posts` table

## Likes
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| liked | boolean |  not null |
| songId | integer |  not null, FK|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|
