# Backend Routes Table

## Users Route

| HTTP Method   | Controller | Action  |  URL        | 
| ------------- | -----------| --------| ---------
| POST          | Users      | CREATE  | /users
| GET           | Users      | INDEX   | /users      |           
| GET           | Users      | SHOW    | /users/:id  |         
| DELETE        | Users      | DESTROY | /users/:id  |  
| PUT           | Users      | UPDATE  | /users/:id  |             

## Artwork Routes


| HTTP Method   | Controller | Action  |  URL        | 
| ------------- | -----------| --------| ---------
| GET           | artwork      | INDEX   | /users/:user_id/artwork      |    
| POST          | artwork      | CREATE   | /users/:user_id/artwork      |   
| GET          | artwork      | SHOW   | /users/:user_id/artwork/:art_id      | 
| PUT          | artwork      | UPDATE   | /users/:user_id/artwork/:art_id      | 
|DELETE | artwork      | DELETE   | /users/:user_id/artwork/:art_id      | 

## Gallery Route

| HTTP Method   | Controller | Action  |  URL        | 
| ------------- | -----------| --------| ---------
| GET           | gallery     | INDEX   | /galleries    |    
| POST          | gallery      | CREATE   | /galleries|   
| GET          | gallery     | SHOW   | /galleries/:id| 
| PUT          | gallery     | UPDATE   | /galleries/:id|| 
|DELETE | gallery      | DELETE   | /gallery/:id| 




   

