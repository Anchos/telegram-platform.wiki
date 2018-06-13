# INIT

## Request

```json
{
  "id": 0,
  "action": "INIT",
  "type": "", // deprecated, but still required at the moment
  "session_id": "XXX"
}
```

## Response

```json
{
  "id": 0,
  "action": "INIT",
  "type": "", //deprecated, but still required at the moment
  "session_id": "XXX",
  "connection_id": "XXX",
  "expires_in": 172800,
  // if session is authenticated
  "user_id": 123456789,
  "first_name": "XXX",
  "username": "XXX",
  "language_code": "XXX",
  "photo": "XXX"
}
```

# FETCH_CHANNELS

## Request

```json
{
  "id": 0,
  "action": "FETCH_CHANNELS",
  "type": "", // deprecated, but still required at the moment
  // pagination
  "count": 0,
  "offset": 0,
  // params
  "title": "XXX",
  "category": "XXX",
  "members": 0,
  "cost": 0
}
```

## Response

```json
{
  "id": 0,
  "action": "FETCH_CHANNELS",
  "type": "", // deprecated, but still required at the moment
  "data": {
    "items": [], // array of channels
    "categories": [
      {
        "category": "XXX",
        "count": 0
      }
    ],
    "total": 0,
    "max_members": 0,
    "max_cost": 0
  }
}
```

# FETCH_CHANNEL

## Request

```json
{
  "id": 0,
  "action": "FETCH_CHANNELS",
  "type": "", // deprecated, but still required at the moment
  "username": "XXX"
}
```

## Response

```json
{
  "id": 0,
  "action": "FETCH_CHANNELS",
  "type": "", // deprecated, but still required at the moment
  "data": {
    "channel": {}
  }
}
```