## `Users`

|column name|  datatype   |details|
|----|:----|:---|
|`id`|    integer   |not null, primary key|
|`username`|    string   |not null,indexed,unique|
|`password_digest`|    string   |not null|
|`session_token`|    string   |not null,indexed,unique|
|`created at`|       datetime |not null|
|`updated at`|       datetime |not null|

.index on username,unique:true

.index on email,unique:true

.index on session_token,unique:true


