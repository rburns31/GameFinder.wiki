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
Example Response  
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
Error Response  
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
Example Response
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
Error Response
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
Example Response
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
### Competitors
```
GET /leagues/:id/competitors
```
Example Response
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