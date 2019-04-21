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
year_published | integer | not null
isbn_13 | integer | not null
cover_url | string |
created_at | datetime | not null
updated_at | datetime | not null

index on title


### Bookshelves
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
title | string | not null
default | boolean | not null
user_id | integer | not null, indexed, unique, foreign key
created_at | datetime | not null
updated_at | datetime | not null

index on [title, user_id], unique true

user_id references user


### Shelvings
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
bookshelf_id | integer | not null, indexed, foreign key
book_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

index on [bookshelf_id, book_id], unique true

author_id references user, book_id references book


### Reviews
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
title | string | not null
body | text | allow_blank
rating | integer | not null
author_id | integer | not null, indexed, unique, foreign key
book_id | integer | not null, indexed, unique, foreign key
created_at | datetime | not null
updated_at | datetime | not null

index on [author_id, book_id] unique true

author_id references user, book_id references book