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
  "photo": "XXX", 
}
```