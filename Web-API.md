## API Endpoint
```
https://fathomless-woodland-78351.herokuapp.com/api
```
## Users
### Sign In  
```
POST /users/sign_in
```
Example Request Body
``` json
{
  "email": "tripp@tripp-roberts.com",
  "password": "password123"
}
```
Example Response Body
``` json
{
  "data": {
    "id": 1,
    "provider": "email",
    "uid": "tripp@tripp-roberts.com",
    "email": "tripp@tripp-roberts.com"
  }
}
```
Error Response Body
``` json
{
  "errors": [
    "Invalid login credentials. Please try again."
  ]
}
```
### Sign Up
```
POST /users
```
Example Request Body  
``` json
{
  "email": "tripp@tripp-roberts.com",
  "password": "password123",
  "password_confirmation": "password123"
}
```
Example Response Body
``` json
{
  "status": "success",
  "data": {
    "id": 1,
    "provider": "email",
    "uid": "tripp@tripp-roberts.com",
    "email": "tripp@tripp-roberts.com",
    "created_at": "2016-02-22T20:55:30.777Z",
    "updated_at": "2016-02-22T20:55:30.777Z"
  }
}
```
Error Response Body
``` json
{
  "status": "error",
  "data": {
    "id": null,
    "provider": "email",
    "uid":"", 
    "email": "tripp1@tripp-roberts.com",
    "created_at": null,
    "updated_at":null
  }, 
  "errors": {
    "email": [
      "address is already in use"
    ],
    "password_confirmation": [
      "doesn't match Password"
    ],
    "full_messages": [
       "Email address is already in use",
       "Password confirmation doesn't match Password"
    ]
  }
}
```
### Preferences
Preferences are polymorphic and can reference either competitors or leagues. The optional "type" url parameter can be used to filter preferences (ex. /user/preferences/league).
```
GET /user/preferences/:type
```
Example Response Body
```json
[
  {
    "preference_type": "Competitor",
    "preference_id": 22859,
    "amount": 1,
    "scale": 2
  }, 
  {
    "preference_type": "Competitor",
    "preference_id": 22860,
    "amount": 1,
    "scale": 2
  },
  {
    "preference_type": "League",
    "preference_id": 1,
    "amount": 4,
    "scale": 5
  },
  {
    "preference_type": "League",
    "preference_id": 2,
    "amount": 2,
    "scale": 5
  }
]
```
Any preference with amount 0 will not be created, as 0 is the default preference.
```
PUT /user/preferences
```
Example Request Bodies
```json
{
  "user": {    
    "preferences_attributes": [ 
      {
        "preference_type": "Competitor",
        "preference_id": 22859,
        "amount": 1,
        "scale": 2
      }, 
      {
        "preference_type": "Competitor",
        "preference_id": 22860,
        "amount": 1,
        "scale": 2
      }
    ]
  }
}
```
or
```json
{
  "user": {    
    "preferences_attributes": [ 
      {
        "preference_type": "League",
        "preference_id": 1,
        "amount": 4,
        "scale": 5
      },
      {
        "preference_type": "League",
        "preference_id": 2,
        "amount": 2,
        "scale": 5
      }
    ]
  }
}
```
Expected Response Body: All user preferences

### Televisions
```
GET /user/televisions
```
Example Response Body
``` json
[
  {
    "id": 1,
    "name": "Living Room",
    "brand": "Samsung",
    "cable_company": "Comcast",
    "selected": true
  },
  {
    "id": 2,
    "name": "Bedroom",
    "brand": "Sony",
    "cable_company": "Comcast",
    "selected": false
  }
]
```
```
POST /user/televisions
```
Example Request Body
```json
{
  "television": {
    "name": "Living Room",
    "brand": "Samsung",
    "cable_company": "Comcast",
    "selected": true
  }
}
```
Expected Response Body: All user televisions

```
PUT /user/televisions/:id
```
Example Request Body
```json
{
  "television": {
    "selected": true
  }
}
```
Expected Response Body: All user televisions

### Channels
```
GET /user/channels
```
Example Response Body
```json
{
  [
    {
      "channel_number": 46,
      "channel_acronym": "ABC",
      "television_id": 1
    },
    {
      "channel_number": 12,
      "channel_acronym": "TNT",
      "television_id": 1
    }
  ]
}
```
```
POST /user/channels
```
Example Request Body
```json
{
  "channels": [
    {
      "channel_number": 46,
      "channel_acronym": "ABC",
      "television_id": 1
    },
    {
      "channel_number": 12,
      "channel_acronym": "TNT",
      "television_id": 1
    }
  ]
}
```
Expected Response Body: All user channels

### Games
```
GET /user/games
```
Example Response Body:
``` json
[
  {
    "score": 88,
    "competitor_1": {
      "id": 28923,
      "league_id": 16,
      "name": "Detroit Tigers"
    },
    "competitor_2": {
      "id": 28915,
      "league_id": 16,
      "name": "Toronto Blue Jays"
    },
    "network": null,
    "start_time": "2016-03-29T13:05:00.000-04:00",
    "league": {
      "id": 16,
      "name": "MLB"
    }
  },
  {
    "score": 0,
    "competitor_1": {
      "id": 28933,
      "league_id": 16,
      "name": "St. Louis Cardinals"
    },
    "competitor_2": {
      "id": 28944,
      "league_id": 16,
      "name": "Washington Nationals"
    },
    "network": "FS-M",
    "start_time": "2016-03-29T13:05:00.000-04:00",
    "league": {
      "id": 16,
      "name": "MLB"
    }
  }
]
```
### Authentication  
Example Headers
```
{
  "Access-Token": "XM1cZm2pMDfrAZjsiktK0g",
  "Client": "5nuZdjxKGPhQTaTvRx0Qrg",
  "Token-Type": "Bearer",
  "UID": "tripp@tripp-roberts.com"
}
```
Error
```json
{
  "errors": [
    "Authorized users only."
  ]
}
```
## Leagues
### Index
```
GET /leagues
```
Example Response Body
``` json
[
  {
    "id": 1,
    "name": "MLB"
  },
  {
    "id": 2,
    "name": "PGA"
  }
]
```
### Competitors
```
GET /leagues/:id/competitors
```
Example Response Body
``` json
[
  {
    "id": 22858,
    "league_id": 1,
    "name": "Toronto Blue Jays"
  },
  {
    "id": 22859,
    "league_id": 1,
    "name": "Tampa Bay Rays"
  }
]
```