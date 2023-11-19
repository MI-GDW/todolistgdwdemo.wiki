# Users

## POST /users
### Request
```javascript
{
"email": "viet.nguyen@th-koeln.de"
}
```
### Response
```javascript
{
"id": "181d2867-c811-4c50-80b6-ec8ea1f0cf86"
"email": "viet.nguyen@th-koeln.de"
}
```

## GET /users/{id}

### Response
```javascript
{
"id": "181d2867-c811-4c50-80b6-ec8ea1f0cf86"
"email": "viet.nguyen@th-koeln.de"
}
```

## PUT /users/{id}

### Requset
```javascript
{
"email": "viet.nguyen@th-koeln.de"
}
```

...

# Tasks

## POST /users/{userId}/tasks
### Request
```javascript
{
"name": "schlafen"
}
```

### Response
```javascript
{
"id": "572da84a-c886-4cff-bc5d-fba2432c3e06",
"name": "viet.nguyen@th-koeln.de",
"open": true,
"createdAt": "Sun Nov 19 23:57:44 CET 2023"
}
```
## GET /users/{userId}/tasks/{id}
### Response
```javascript
{
"id": "572da84a-c886-4cff-bc5d-fba2432c3e06",
"name": "schlafen",
"open": true,
"createdAt": "Sun Nov 19 23:57:44 CET 2023"
}
```
## GET /users/{userId}/tasks
### Response
```javascript
[
 {
 "id": "572da84a-c886-4cff-bc5d-fba2432c3e06",
 "name": "schlafen",
 "open": true,
 "createdAt": "Sun Nov 19 23:57:44 CET 2023"
 },
 {
 "id": "8111053a-3b58-4f04-9bc2-facd269f46d96",
 "name": "essen",
 "open": true,
 "createdAt": "Sun Nov 19 23:57:50 CET 2023"
 }
]
```
## PUT /users/{userId}/tasks/{id}
### Request
```javascript
{
"name": "schlafen",
"open": false
}
```



