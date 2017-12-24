| A   | B    | C     |
|-----|------|-------|
| A1  | B1   |   \   |
|     |      |       |
|     | here |       |
|     |      | there |
|     |      |       |
| eve | ry   | where |
|     |      |       |

//Uncertain how to make a table??

| column    | type     |details
| :------------- | :------------- |:------------- |
| id      | int      |null-false, primary key|

##Users

| Column             | Type    | Allow_Null | Details         |
|--------------------|---------|------------|-----------------|
| id                 | integer | false      | primary_key     |
| username           | string  | false      | indexed         |
| password_digest    | string  | false      |                 |
| email              | string  | false      | unique, indexed |
| session_token      | string  | false      | unique, indexed |
| profile_picture_id | integer | false      | foreign_key     |
| personal_statement | string  | true       |                 |
| location           | string  | true       |                 |
id: int null-false primary 

username: string null-false indexed

password_digest: string null-false

email: string null-false unique indexed

session_token: string null-false unique indexed

profile_pictue_id: int foreign_key

personal_statement: string


##Images

id: int null-false primary 

user_id: int null-false foreign_key 

image: "uuuuuh...." null-false

(can we enforce uniqueness on image per user? SHOULD we?)



##Comments

id: int null-false primary 

user_id: int null-false foreign_key indexed

picture_id: int null-false foreign_key indexed

parent_comment_id: int foreign_key indexed

body: string null-false 





##Likes

id: int null-false primary 

user_id: int null-false foreign_key indexed

image_id: int null-false foreign_key indexed

index on [user_id, image_id] unique



##follows

id: int null-false primary 

follower_id: int null-false foreign_key indexed

followee_id: int null-false foreign_key indexed

index on [follower_id, followee_id] unique



user_id references users
image_id references images
comment_id references comments (might not be necessary)



