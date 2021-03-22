# Journal

## Get widgets
Get widgets which appear in the journal for a date range.\
Endpoint: `/api/journal/{date}`\
Method: `GET`

Response body:
| Parameter    | Type             | Description |
| ------------ |------------------| ----------- |
| widgetData   | `widget[]`         | widgets in the journal for the date range |
| calendarData | `calendar_event[]` | all calendar widget data |
| habitData    | `habit[]`          | all habit tracker widget data |
| textData     | `text[]`           | all text widget data |
| todoData     | `todo_task[]`      | all todolist widget data |

_Example_:\
`GET /api/journal/2021-02-03`

Response:

`200 OK`

``` json
{
    "widgetData": [
        {
            "_id": "60586d12bbf8b300088c80b7",
            "date": "2021-02-03T00:00:00.000Z",
            "position": {
                "row": 1,
                "col": 1
            },
            "type": "todo",
            "__v": 0
        }
    ],
    "calendarData": [],
    "habitData": [],
    "textData": [],
    "todoData": [
        {
            "completed": false,
            "_id": "60585cde2577662678bad90b",
            "name": "Lorem",
            "createdDate": "2021-01-01T00:00:00.000Z",
            "dueDate": "2021-01-01T00:00:00.000Z",
            "__v": 0,
            "isOverdue": true
        }
    ]
}
```

Status codes:

`200 OK`: all widgets and associated data found and returned

## Add widget
Add widget in journal (widget data must be created separately).\
Endpoint: `/api/journal`\
Method: `POST`

Request body:
| Parameter    | Type              | Description |
| ------------ |-------------------| ----------- |
| date         | string            | date (`yyyy-mm-dd`) in the journal to add the widget to |
| position     | `position`        | position of widget in journal for specified date |
| type         | string            | type of widget (fixed values: `"todo"`, `"calendar"`, `"text"`, `"habit_tracker"`) |

``` json
position: {
  "row": number,
  "col": number
}
```

Response body:
| Parameter    | Type           | Description |
| ------------ |----------------| ----------- |
| widget       | `widget`       | newly created widget |
| data         | _variable_       | data associated with new widget; type depends on widget type |

_Example_:\
`POST /api/journal`

Request body:
``` json
{
  "date": "2021-02-03",
  "position": {
    "row": 1,
    "col": 1
  },
  "type": "todo"
}
```

Response:

`201 Created`

``` json
{
    "widget": {
        "_id": "60586d12bbf8b300088c80b7",
        "date": "2021-02-03T00:00:00.000Z",
        "position": {
            "row": 1,
            "col": 1
        },
        "type": "todo",
        "__v": 0
    },
    "data": [
        {
            "completed": false,
            "_id": "60585cde2577662678bad90b",
            "name": "Lorem",
            "createdDate": "2021-01-01T00:00:00.000Z",
            "dueDate": "2021-01-01T00:00:00.000Z",
            "__v": 0,
            "isOverdue": true
        }
    ]
}
```

Status codes:

`201 Created`: widget added successfully\
`400 Bad Request`: invalid request body

## Update widget
Update widget in journal (e.g. change position).\
Endpoint: `/api/journal/{id}`\
Method: `PUT`

Request body:
| Parameter    | Type              | Description |
| ------------ |-------------------| ----------- |
| date         | string            | new date (`yyyy-mm-dd`) in the journal to move the widget to |
| position     | `position`        | new position in journal for specified date to move the widget to |
| type         | string            | new type of widget (i.e. 'todo', 'calendar', etc.) |

``` json
position: {
  "row": number,
  "col": number
}
```

_Example_:\
`PUT /api/journal/60586d12bbf8b300088c80b7`

Request body:
``` json
{
  "date": "2021-02-04",
  "position": {
    "row": 2,
    "col": 2
  },
  "type": "todo"
}
```

Response:

`204 No Content`

Status codes:

`204 No Content`: widget updated successfully\
`400 Bad Request`: invalid request id or body

## Delete widget
Delete widget in journal.\
Endpoint: `/api/journal/{id}`\
Method: `DELETE`

_Example_:\
`DELETE /api/journal/60586d12bbf8b300088c80b7`

Response:

`204 No Content`

Status codes:

`204 No Content`: widget deleted successfully\
`400 Bad Request`: invalid request id

# Todo

## Create todo task
Create new todo task.\
Endpoint: `/api/todo`\
Method: `POST`

Request body:
| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| name         | string | name of task |
| createdDate  | string | date task created (`yyyy-mm-dd`) |
| dueDate      | string | date task due (`yyyy-mm-dd`) |
| completed    | bool   | initialise to false |

Response body:
| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| name         | string | name of new task |
| createdDate  | string | date new task created (`yyyy-mm-dd`) |
| dueDate      | string | date new task due (`yyyy-mm-dd`) |
| completed    | bool   | is new task completed |
| _id          | string | implicit database id of new task |
| __v          | int    | version key |

_Example_:\
`POST /api/todo`

Request body:
``` json
{
  "name": "task1",
  "createdDate": "2021-01-01",
  "dueDate": "2021-01-02",
  "completed": false
}
```

Response:

`201 Created`

``` json
{
    "completed": false,
    "_id": "6058fdff00f89713cc5cefcf",
    "name": "task1",
    "createdDate": "2021-01-01T00:00:00.000Z",
    "dueDate": "2021-01-02T00:00:00.000Z",
    "__v": 0
}
```

Status codes:

`201 Created`: todo task created successfully\
`400 Bad Request`: invalid request body

## Update todo task
Update existing todo task.\
Endpoint: `/api/todo/{id}`\
Method: `PUT`

Request body:
| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| name         | string | name of task |
| createdDate  | string | date task created (`yyyy-mm-dd`) |
| dueDate      | string | date task due (`yyyy-mm-dd`) |
| completed    | bool   | is task completed |

_Example_:\
`PUT /api/todo/6058fdff00f89713cc5cefcf`

Request body:
``` json
{
  "name": "task1",
  "createdDate": "2021-01-01",
  "dueDate": "2021-01-03",
  "completed": true
}
```

Response:

`204 No Content`

Status codes:

`204 No Content`: todo task updated successfully\
`400 Bad Request`: invalid request id or body

## Delete todo task
Delete existing todo task.\
Endpoint: `/api/todo/{id}`\
Method: `DELETE`

_Example_:\
`DELETE /api/todo/6058fdff00f89713cc5cefcf`

Response:

`204 No Content`

Status codes:

`204 No Content`: todo task deleted successfully\
`400 Bad Request`: invalid request id

# Calendar

## Create calendar event
Create new calendar event.\
Endpoint: `/api/calendar`\
Method: `POST`

Request body:
| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| name         | string | name of event |
| startTime    | string | event start time (ISO format) |
| endTime      | string | event end time (ISO format) |

Response body:
| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| name         | string | name of new event |
| startTime    | string | new event start time (ISO format) |
| endTime      | string | new event end time (ISO format) |
| _id          | string | implicit database id of new event |
| __v          | int    | version key |

_Example_:\
`POST /api/calendar`

Request body:
``` json
{
  "name": "event1",
  "startTime": "2021-01-01T00:00:00",
  "endTime": "2021-01-01T12:00:00"
}
```

Response:

`201 Created`

``` json
{
    "_id": "60590dad00f89713cc5cefd0",
    "name": "event1",
    "startTime": "2020-12-31T11:00:00.000Z",
    "endTime": "2020-12-31T23:00:00.000Z",
    "__v": 0
}
```

Status codes:

`201 Created`: calendar event created successfully\
`400 Bad Request`: invalid request body

## Update calendar event
Update existing calendar event.\
Endpoint: `/api/calendar/{id}`\
Method: `PUT`

Request body:
| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| name         | string | name of event |
| startTime    | string | event start time (ISO format) |
| endTime      | string | event end time (ISO format) |

_Example_:\
`PUT /api/calendar/60590dad00f89713cc5cefd0`

Request body:
``` json
{
  "name": "event1",
  "startTime": "2021-01-01T00:00:00",
  "endTime": "2021-01-01T23:59:59"
}
```

Response:

`204 No Content`

Status codes:

`204 No Content`: calendar event updated successfully\
`400 Bad Request`: invalid request id or body

## Delete calendar event
Delete existing calendar event.\
Endpoint: `/api/calendar/{id}`\
Method: `DELETE`

_Example_:\
`DELETE /api/calendar/60590dad00f89713cc5cefd0`

Response:

`204 No Content`

Status codes:

`204 No Content`: calendar event deleted successfully\
`400 Bad Request`: invalid request id