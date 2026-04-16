# Restful Endpoints

## Events
| Action| Method | Path|
|:-----------|:------------:|------------:|
| list all     | GET      | /api/events      |
| list one     | GET      | /api/events:id     |
| create    | POST    | /api/events    |
| update    | PUT    | /api/events:id    |
| delete    | DELETE    | /api/events:id    |

## Users
| Action | Method | Path|
|:-----------|:------------:|------------:|
| create account      | POST      | /api/users/create      |
| edit account    | PUT      | /api/users/edit/:id      |
| delete account    | DELETE    | /api/users/delete/:id    |
| retrieve account    |GET    | /api/users/:id   |

| Action | Method | Path |
|:-----------|:------------:|------------:|
| Login    | POST      | /auth/login     |
| Log out    | POST      | /auth/logout     |
