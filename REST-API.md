# REST API documentation
## Pop message from queue
### Schema
`GET /<queue>`

#### Response (success)
```json
{
    "message": {
        "id": "123e4567-e89b-12d3-a456-426655440000",
        "body": "Test",
        "state": {
            "status": "Transit",
            "tries": 1,
            "max_tries": 3
        },
        "time": {
            "offset": 3600,
            "timestamp": 1592138530,
            "delay": 1592138540,
            "timeout": {
                "max": 60,
                "obtained_at": 1592138545
            }
        }
    }
}
```

#### Response (no message available)
```json
{
    "status": 404,
    "message": "No message available"
}
```

### Description
Pop first available message.

Messages without delay are returned in order that they are sent.

## Send message to queue
### Schema
`POST /<queue>`

#### Request
```json
{
    "body": "Test",
    "max_tries": 3,
    "timeout": 60,
    "offset": 3600,
    "delay": 10
}
```

#### Response
```json
{}
```

### Description
Send message to queue.

Only `body` key is required, as every other key has a default value:
```json
{
    "max_tries": 1,
    "timeout": 30,
    "offset": 0,
    "delay": null
}
```

## Delete message from queue
### Schema
`DELETE /<queue>`

#### Request
```json
{
    "id": "123e4567-e89b-12d3-a456-426655440000"
}
```

#### Response (success)
```json
{
    "message": {
        "id": "123e4567-e89b-12d3-a456-426655440000",
        "body": "Test",
        "state": {
            "status": "Transit",
            "tries": 1,
            "max_tries": 3
        },
        "time": {
            "offset": 3600,
            "timestamp": 1592138530,
            "delay": 1592138540,
            "timeout": {
                "max": 60,
                "obtained_at": 1592138545
            }
        }
    }
}
```

#### Response (message not found)
```json
{
    "status": 404,
    "message": "Message not found"
}
```

### Description
Delete message from queue.

## Return message to queue
### Schema
`POST /<queue>/requeue`

#### Request
```json
{
    "id": "123e4567-e89b-12d3-a456-426655440000"
}
```

#### Response (success)
```json
{}
```

#### Response (message not found)
```json
{
    "status": 404,
    "message": "Message not found"
}
```

### Description
Return message to queue, incrementing its try count.

Message will be collected by GC if there are no more tries left.

## Get queue size
### Schema
`GET /<queue>/size`

#### Response (success)
```json
{
    "size": 1
}
```

### Description
Get queue message count.

## Clear queue
### Schema
`POST /<queue>/clear`

#### Response (success)
```json
{}
```

### Description
Delete all messages in queue.

## General errors
### Queue not found
```json
{
    "status": 404,
    "message": "Queue not found"
}
```