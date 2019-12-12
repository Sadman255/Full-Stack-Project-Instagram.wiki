## `Posts`

|column name|  datatype   |details|
|----|:----|:---|
|`id`|    integer   |not null, primary key|
|`body`|    string   |not null,indexed,unique|
|`user_id`|    integer  |not null,indexed,foreign_key|
|`created at`|       datetime |not null|
|`updated at`|       datetime |not null|

.user_id references user

.index on user_id,unique:true

