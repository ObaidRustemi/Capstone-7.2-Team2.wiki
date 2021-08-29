## PSQL Database Schema

### users 

| Column Name | Datatype    | Constraints |
| ----------- | ----------- | ----------- |
| username    | TEXT        | not null    |
| email       | TEXT        | not null    |
| password    | TEXT        | not null    |
| is_artist   | BOOLEAN     | not null    |
| is_gallery  | boolean     | not null    |
   

### artists 

| Column Name | Datatype    | Constraints        |
| ----------- | ----------- | -----------        |
| artist_name | TEXT        | not null           |
| user_id     | INT         | not null           |
| number.     | INT.        | not null.          |

### artwork 

| Column Name | Datatype    | Constraints        |
| ----------- | ----------- | -----------        |
| title.      | TEXT        | not null           |
| artist_id   | INT         | not null           |
| image.      | TEXT        | not null.          |

### galleries

| Column Name | Datatype    | Constraints        |
| ----------- | ----------- | -----------        |
| gallery_name | TEXT        | not null           |
| user_id     | INT         | not null           |
| contact     | INT.        | not null.          |


