| Ressource                        | HTTP-Verb | Semantik                         | Content-Type (Response) | Content-Type (Request) | Statuscode |
|----------------------------------|-----------|----------------------------------|-------------------------|------------------------|------------|
| /users                           | POST      | Create user                      | JSON                    | JSON                   | 201 400    |
| /users                           | GET       | Read all users                   | JSON                    |                        | 200        |
| /users/{id}                      | GET       | Get user                         | JSON                    |                        | 200 404    |
| /users/{id}                      | PUT       | Update user                      |                         | JSON                   | 204        |
| /users/{id}                      | DELETE    | Delete user                      |                         |                        | 204        |
| /users                           | DELETE    | Delete all users                 |                         |                        | 204        |
| /users/{id}/tasks                | POST      | Create task for user             | JSON                    | JSON                   | 201        |
| /users/{id}/tasks                | GET       | Get all tasks of user            | JSON                    |                        | 200        |
| /users/id/tasks?open=true\|false | GET       | Get all open/closed tasks ofuser | JSON                    |                        | 200        |
| /users/{id}/tasks/{taskId}       | GET       | GET task of user                 | JSON                    |                        | 200        |
| …                                | …         | …                                | …                       | …                      | …          |
