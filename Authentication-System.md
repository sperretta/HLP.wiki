# Authentication System #

The authentication system works with a RESTful API.

A web server runs on port 8089 and allows for the following functions:

## Authenticate ##

### Endpoint ###

`/auth`

### Payload ###

```
{
    "username": "username",
    "password": "password"
}
```

### Response ###

```
{
    "username": "username",
    "authToken": "authToken",
    "expiry": "expiry"
}
```

## Invalidate Token ##

### Endpoint ###

`/invalidate`

### Payload ###

```
{
    "authToken": "authToken"
}
```

### Response ###

```
{
    "success": "true"
}
```

## Refresh Token ##

### Endpoint ###

`/refresh`

### Payload ###

```
{
    "authToken": "authToken"
}
```

### Response ###

```
{
    "username": "username",
    "authToken": "authToken",
    "expiry": "expiry"
}
```

## Run Query ##

### Endpoint ###

`/query`

### Payload ###

```
{
    "authToken": "authToken",
    "query": "query"
}
```

### Response ###

```
{
    "result": {
        ...
    }
}
```