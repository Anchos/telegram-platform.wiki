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

## Request

https://t.me/medev_bot?start=${connection_id}

## Response

```json
{
  "user_id": 123456789,
  "first_name": "XXX",
  "username": "@XXX",
  "language_code": "XXX",
  "photo": "XXX"
}
```

# LOGOUT
Disassociate the session and telegram user

## Request

```json
{
  // only common fields
}
```

## Response

```json
{
  // empty object in case of success, error message if don't
}
```

# GET_CATEGORIES
Get the list of available categories for channels

## Request

```json
{
  // only common fields
}
```

## Response

```json
{
  "items": [
    {
      "id": 1,  // int, numeric ID of category, used in API requests
      "name": "XXX",  // str, name of category
    }
  ],
  "total": 1, // int, items array length
}
```

# FETCH_CHANNELS

## Request

```json
{
  "count": 0, // optional int, limit results array size
  "offset": 0, // optional int, paginate over results array
  "title": "XXX", // optional str, search substring in channel title, case insensitive
  "category_id": 1, // optional int, get channels from some category
  "members": [0, 0], // optional array of int, must be .length === 2, get channels with members between arr[0] and arr[1]
  "cost": [0, 0], // optional array of int, must be .length === 2, get channels with cost between arr[0] and arr[1]
  "likes": [0, 0], // optional array of int, must be .length === 2, get channels with likes between arr[0] and arr[1]
  "mut_promo": true, // optional bool, get channels with set/unset mutual promotion flag
  "verified": true, // optional bool, get only verified/unverified channels
  "partner": true, // optional bool, get channels with currently active/unactive premium status
}
```

## Response

```json
{
  "data": {
    "items": [
      {
        "category": "XXX",
        "cost": 0,
        "description": "XXX",
        "id": 0,
        "language": "XXX",
        "members": 0,
        "members_growth": 0,
        "photo": "XXX",
        "telegram_id": -1,
        "title": "XXX",
        "username": "@XXX",
        "verified": true,
        "views": 0,
        "views_growth": 0,
        "vip": true,
        "likes": 0
      }
    ], // array of channels
    "total": 0,
    "max_members": 0,
    "max_cost": 0,
    "max_likes": 0
  }
}
```

# FETCH_CHANNEL

## Request

```json
{
  "username": "@XXX" // required
}
```

## Response

```json
{
  "data": {
    "channel": {
      "category": "XXX",
      "cost": 0,
      "description": "XXX",
      "id": 0,
      "language": "XXX",
      "members": 0,
      "members_growth": 0,
      "photo": "XXX",
      "telegram_id": -1,
      "title": "XXX",
      "username": "@XXX",
      "verified": true,
      "views": 0,
      "views_growth": 0,
      "vip": true,
      "likes": 0
    }
  }
}
```

# VERIFY_CHANNEL

## Request

```json
{
  "username": "@XXX" // required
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
  "username": "@XXX" // required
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

# LIKE_CHANNEL

## Request

```json
{
  "username": "@XXX" // required
}
```

## Response

```json
{
  "liked": true
  OR
  "error": "XXX"
}
```

# DISLIKE_CHANNEL

## Request

```json
{
  "username": "@XXX" // required
}
```

## Response

```json
{
  "disliked": true
  OR
  "error": "XXX"
}
```

