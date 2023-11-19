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

### Requeset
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
"email": "viet.nguyen@th-koeln.de"
}
```


