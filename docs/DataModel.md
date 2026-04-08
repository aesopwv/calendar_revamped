# Data Model

## Entity Overview
- user
- event

## Entity Definitions

### User
A user will have 4 columns
1. id (int)
2. username (string)
3. email (string)
4. password (string)

### Event
> An event will have 9 total columns
- 3 necessary pieces of data
- 6 optional pieces of data

| Name | Type | Description |
|:-----------|:------------:|------------:|
| id     | int      | an id to access the event     |
| date     | date       | the date the event occurs      |
|title|string|title of the event|
|type|string|type of event eg. work, school, family, friends|
|description|string|a description of the event and what's going on|
|note|string|any additional notes about the event|
|address|string|the location of the event, later to be integrated with google maps api|
|length|int|how long the event lasts|
|recurrence|int|how often the event recurs|

## Relationships
>The following diagram portrays the relationship between a user, an event, and data within the event
```mermaid
    ---
title: User-event relationship example
---
erDiagram
    USER ||--o{ EVENT : creates
    EVENT ||--|{ DATA : contains
    USER ||..|{ DATA : views
```
