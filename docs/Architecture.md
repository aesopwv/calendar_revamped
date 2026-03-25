# Architecture

## Overview
This is a relatively basic application with html pages for the front end and javascript for the backend, using node to create a server, express to help create endpoints, and a MariaDB MySql database to store data.

## System Diagrams
link: ![IMG_6917](/content/1774024471168-IMG_6917.jpeg)

## Components
HTML Front end
Express assisted API endpoints
MariaDB MySql Database

## Data Flow

### Create
1. Client sends data as POST /resource request with data in JSON format
2. API validates data and sends 400 if it's invalid
3. A row is created in the database storing the data created by user
```mermaid
graph TD
    A[data] --> B{is valid}
    B -->|Yes| C[send to database]
    B -->|No| D[Error]
    C --> E[data is stored]
```

### Read
1. Client sends GET /resources request for data with specific attributes (eg. every event in a given month)
2. API validates the request
3. Data is returned in JSON format in response body


```mermaid
graph TD
    A[parameters] --> B[database]
    B --> C{unchecked data}
    C --> |Yes| D{data meets parameters}
    D --> |Yes| E[add to response body]
    D--> |No| B
    C --> |No| F[return data]
```

### Update
1. Client sends data as PUT /resources/:id request in place of another piece of data
2. API validates data and checks for data to be replaced, sends 400 or 404 if invalid
3. The specified row is updated if it exists, if not a new row is created storing the data from request.body

```mermaid
graph TD
    A[data] -->E[database]
    B[id] -->C{exists}
    C -->|Yes| A
    C -->|No| D[404 not found]
```

### Delete
1. Client sends DELETE /resources/:id request for row(s) of data in database
2. API validates request and sends 404 if it's invalid
3. Row(s) specified are deleted from database

```mermaid
graph TD
    A[data to delete] --> B{exists}
    B -->|Yes| C[delete data]
    B -->|No| D[404 error]
```

## External Dependencies
Google Maps API
