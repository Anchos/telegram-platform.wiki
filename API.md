# Any Generic Request
```json
{
  "id": 0, // required
  "action": "XXX" // required
}
```

# INIT

## Request

```json
{
  "session_id": "XXX" // optional
}
```

## Response

```json
{
  "session_id": "XXX",
  "connection_id": "XXX",
  "expires_in": 172800
}
```

# AUTH

After login button has been pressed and client pressed **start** in bot

## Response

```json
{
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
  "count": 0, // optional
  "offset": 0, // optional
  "title": "XXX", // optional
  "category": "XXX", // optional
  "members": [0, 0], // optional, must be .length === 2
  "cost": [0, 0] // optional, must be .length === 2
}
```

## Response

```json
{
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
  "username": "XXX" // required
}
```

## Response

```json
{
  "data": {
    "channel": {}
  }
}
```

# VERIFY_CHANNEL

## Request

```json
{
  "username": "XXX" // required
}
```

## Response

```json
{
  "is_admin": true
  OR
  "error": "XXX"
}
```

# UPDATE_CHANNEL

## Request

```json
{
  "username": "XXX" // required
}
```

## Response

```json
{
  "updated": true
  OR
  "error": "channel does not exist"
}
```