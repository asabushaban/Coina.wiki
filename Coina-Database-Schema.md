# Overview

## Database Schema

## `users`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | int       | primary key, increment    |
| name         | varchar   | not null                  |
| username     | varchar   | not null                  |
| email        | email     | not null, unique          |
| password     | varchar   | not null                  |
| created_at   | datetime  | not null                  |
| updated_at   | datetime  | not null                  |

## `questions`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| title       | varchar   | not null                         |
| body        | varchar   | not null                         |
| user_id     | integer   | foreign key                      |
| created_at  | datetime  | not null                         |
| updated_at  | datetime  | not null                         |

`user_Id` references `user` table

## `answer`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| body        | varchar   | not null                         |
| user_id     | integer   | foreign key                      |
| questions_id| integer   | foreign key                      |
| created_at  | datetime  | not null                         |
| updated_at  | datetime  | not null                         |

`user_Id` references `user` table

`questions_Id` references `questions` table

## `follows`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| follower_id | integer   | foreign key                      |
| followed_id | integer   | foreign key                      |

`follower_Id` references `user` table

`followed_Id` references `user` table

## `upvote_question`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| user_id     | integer   | foreign key                      |
| question_id | integer   | foreign key                      |

`user_Id` references `user` table

`question_Id` references `question` table

## `upvote_answer`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| user_id     | integer   | foreign key                      |
| answer_id   | integer   | foreign key                      |

`user_Id` references `user` table

`answer_Id` references `answer` table
