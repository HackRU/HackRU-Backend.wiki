Welcome to the HackRU-Backend wiki! We'll be using Typescript, Node.js, and Serverless to set up our backend.

# Endpoints: 

## /authorize:

**METHOD:** POST

**BODY REQUEST TYPE:** JSON

**EXAMPLE BODY REQUEST:**

```
"email": "hacker@hackru.org",
"password": "plain-text-password"
```

**Return:**


| Situation           | Return Value              
|---------------------|----------------------------|
| Wrong password      | {'statusCode': 403, message: 'Wrong password'}             
| Email doesn't exist in DB | {'statusCode': 403, message: 'Invalid email'}              
| Success Auth        | {'statusCode': 200, message: 'Authentication Successful', token}
| Internal error      | {'statusCode': 500, message: 'Internal server error'}

***


## /attend_event:

**METHOD**: POST 

**BODY REQUEST TYPE**: JSON

**EXAMPLE BODY REQUEST**:

```
auth_email: "AuthUser@gmail.com" (this user must have role director/organizer),
auth_token: "authentication-token",
qr: "hacker-email@hackru.org",
event: "dinner", 
again: true/false (optional) - whether an event can be checked in again (more than once)
```
**RETURN:**

| Situation | Return value |
|-----------------|-----------------|
| Auth token not valid | {'statusCode': 401, message: 'Unauthorized'} |
| Hacker (qr) not found | {'statusCode': 404, message: 'User not found'} |
| Auth user (auth_email) not found | {'statusCode': 404, message: 'Auth user not found'} |
| Auth user does not have roles organizer/director | {'statusCode': 401, message: 'Only directors/organizers can call this endpoint.'} |
| User tries to check into an event that can only be attended once and they have already checked into that event once before (again = false)| {'statusCode': 409, message: 'User already checked into event.'} |
| Success check-in | {'statusCode': 200, message: 'user successfully checked into event'} |
| Internal error | {'statusCode': 500, message: 'Internal server error'} |


***

## /create: 


