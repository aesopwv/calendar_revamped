# Restful Endpoints

## Events
| Action| Method | Path|
|:-----------|:------------:|------------:|
| list all     | GET      | /events      |
| list one     | GET      | /events:id     |
| create    | POST    | /events    |
| update    | PUT    | /events:id    |
| delete    | DELETE    | /events:id    |

## Users
| Action | Method | Path|
|:-----------|:------------:|------------:|
| create account      | POST      | /users/create      |
| edit account    | PUT      | /users/edit/:id      |
| delete account    | DELETE    | /users/delete/:id    |
| retrieve account    |GET    | /users/:id   |

## Authentication
| Action| Method | Method |
|:-----------|:------------:|------------:|
| create a temporary token on refresh     | POST       | /auth/refresh      |
| log out the user, delete access token    | POST       | /auth/logout      |
| log in the user, create access token    | POST    | /auth/login |