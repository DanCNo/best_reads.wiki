# Schema


### Users
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

index on username


### Books
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
title | string | not null
description | string | not null
author | string | not null
pages | integer | not null
published_date | date | not null
bookshelf_id | integer | allow_nil, indexed, unique, foreign key
created_at | datetime | not null
updated_at | datetime | not null

index on title, bookshelf_id

bookshelf_id references bookshelf


### Bookshelves
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
title | string | not null
user_id | integer | not null, indexed, unique, foreign key
created_at | datetime | not null
updated_at | datetime | not null

index on title, user_id

user_id references user


### Reviews
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
title | string | not null
body | text | allow_nil
rating | integer | not null
author_id | integer | not null, indexed, unique, foreign key
book_id | integer | not null, indexed, unique, foreign key
created_at | datetime | not null
updated_at | datetime | not null

index on author_id, book_id

author_id references user, book_id references book


### Comments
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
body | text | allow_nil
author_id | integer | not null, indexed, unique, foreign key
book_id | integer | not null, indexed, unique, foreign key
created_at | datetime | not null
updated_at | datetime | not null

index on author_id, book_id

author_id references user, book_id references book


### Status
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
user_id | integer | not null, indexed, unique, foreign key
book_id | integer | not null, indexed, unique, foreign key
current_status | string | not null, default: "Not read"
created_at | datetime | not null
updated_at | datetime | not null

index on user_id, book_id

user_id references user, book_id references book