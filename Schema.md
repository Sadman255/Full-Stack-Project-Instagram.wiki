## `Users`

|column name|  datatype   |details|
|----|:----|:---|
|`id`|    integer   |not null, primary key|
|`username`|    string   |not null,indexed,unique|
|`email`|    string   |not null,unique|
|`bio`|    text   |not null,unique|
|`password_digest`|    string   |not null|
|`session_token`|    string   |not null,indexed,unique|
|`created at`|       datetime |not null|
|`updated at`|       datetime |not null|

.index on username,unique:true

.index on session_token,unique:true




## `Images`

|column name|  datatype   |details|
|----|:----|:---|
|`id`|    integer   |not null, primary key|
|`caption`|    string   |not null,indexed,unique|
|`user_id`|    integer  |not null,indexed,foreign_key|
|`created at`|       datetime |not null|
|`updated at`|       datetime |not null|

.user_id references user

.index on user_id,unique:true



## `Comments`

|column name|  datatype   |details|
|----|:----|:---|
|`id`|    integer   |not null, primary key|
|`image_id`|    integer  |not null,indexed,foreign_key|
|`user_id`|    integer  |not null,indexed,foreign_key|
|`body`|    string   |not null,indexed,unique|
|`created at`|       datetime |not null|
|`updated at`|       datetime |not null|

.user_id references user

.image_id references image

.index on user_id,unique:true

.index on image_id,unique:true



## `Likes`

|column name|  datatype   |details|
|----|:----|:---|
|`id`|    integer   |not null, primary key|
|`user_id`|    integer  |not null,indexed,foreign_key|
`image_id`|    integer  |not null,indexed,foreign_key|
|`created at`|       datetime |not null|
|`updated at`|       datetime |not null|

.user_id references user

.image_id references image

.index on user_id,unique:true

.index on image_id,unique:true



## `Followers`

|column name|  datatype   |details|
|----|:----|:---|
|`id`|    integer   |not null, primary key|
|`followed_by_id`|    integer  |not null,indexed,foreign_key|
`following_id`|    integer  |not null,indexed,foreign_key|
|`created at`|       datetime |not null|
|`updated at`|       datetime |not null|

.followed_by_id references user

.following_id references user

.index on followed_by_id,unique:true

.index on following_id,unique:true





