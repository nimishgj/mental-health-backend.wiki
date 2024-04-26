## Create User
Created User based on provided params

### Authentication
None

### URL
`POST /api/v1/users`

### Request Form Data
| Parameter |   Type  | Description                           | Requirement Type |
|-----------| --- |---------------------------------------| --- |
| name      | string | Name of the user                      | Required |
| email     | string | Email of the user                     | Required |
| username  | string | Desired username for the user account | Required |
| name      | string | Desired password for the user account | Required |

### _Example Request_
```Javascript
let boardData = {
    "name": "My name",
    "username":"My username",
    "password":"My password",
    "email":"myemail@domain.com"
};

let formData = new FormData();
formData.append("name", boardData.name);
formData.append("email", boardData.email);
formData.append("username", boardData.username);
formData.append("password", boardData.password);

fetch('http://localhost:3000/api/v1/users', {
    method: 'post',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                      |
|-----------|---------|--------------------------------------------------|
| success   | boolean | Status indicating if the user was created or not |
| user      | Object  | User object with id                              |
| message   | String  | Description of the status                        |

### _Example Response_
```json
{
  "status": true,
  "message": "User Created Successfully",
  "user": {
    "name": "My name",
    "username": "My username",
    "password": "My password",
    "email": "myemail@domain.com",
    "isVerified": false,
    "notificationPreference": false,
    "_id": "user_id",
    "__v": 0
  }
}
```

***

## Login User
Login specific User

### Authentication
None

### URL
`POST /api/v1/users/login`

### Request Form Data
| Parameter | Type   | Description          | Requirement Type |
|-----------|--------|----------------------| --- |
| email     | String | Email of the User    | Required |
| password  | String | Password of the User | Required |

### _Example Request_
```Javascript
let boardData = {
    "email": "myemail@domain.com",
    "password": "My password"
};

let formData = new FormData();
formData.append("email", boardData.email);
formData.append("password", boardData.password);

fetch('http://localhost:3000/api/v1/users/login', {
    method: 'post',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```
### Response Parameters
| Parameter | Type    | Description                                        |
|-----------|---------|----------------------------------------------------|
| status    | boolean | Status indicating if the user was logged in or not |
| message   | String  | Description of the status                          |
| user      | object  | Object of logged in user                           |

### _Example Response_
```json
{
  "status": true,
  "message": "User Logged In Successfully",
  "user": {
    "_id": "user_id",
    "name": "My name",
    "username": "my username",
    "password": "My password",
    "email": "myemail@domain.com",
    "isVerified": true,
    "notificationPreference": false,
    "__v": 0
  }
}
```

***
## Verify User
verify specific User

### Authentication
None

### URL
`PUT /api/v1/users`

### Request Form Data
| Parameter     | Type    | Description                           | Requirement Type |
|---------------|---------|---------------------------------------| --- |
| token         | integer | token of the user retrieved from mail | Required |
| userId        | String  | Id of the user who is to be verified  | Required |

### _Example Request_
```Javascript
let boardData = {
    "token": 0000,
    "userId": "<user_id>"
};

let formData = new FormData();
formData.append("token", boardData.token);
formData.append("userId", boardData.userId);

fetch('http://localhost:3000/api/v1/users', {
    method: 'put',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                       |
|-----------|---------|---------------------------------------------------|
| success   | boolean | Status indicating if the user was verified or not |
| message   | String  | Description of the status                         |

### _Example Response_
```json
{
  "success": true,
  "message": "Account Verified Please Login to Continue"
}
```

***

## Request for Password Change
Request for password change for a specific user

### Authentication
None

### URL
`GET /api/v1/users/changePassword`

### Request Form Data
| Parameter | Type   | Description                 | Requirement Type |
|-----------|--------|-----------------------------| --- |
| username  | String | Username of a specific User | Required |

### _Example Request_
```Javascript
let boardData = {
    "username": "My uesrname",
};

let formData = new FormData();
formData.append("username", boardData.username);

fetch('http://localhost:3000/api/v1/users/changePassword', {
    method: 'get',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                   |
|-----------|---------|-----------------------------------------------|
| success   | boolean | Status indicating if the mail was sent or not |
| message   | String  | Description of the status                     |

### _Example Response_
```json
{
  "success": true,
  "message": "Email Sent Successfully"
}
```

***

## Change Password
Change the password of a specific user

### Authentication
None

### URL
`POST /api/v1/users/changePassword`

### Request Form Data
| Parameter | Type    | Description                           | Requirement Type |
|-----------|---------|---------------------------------------| --- |
| token     | integer | token of the user retrieved from mail | Required |
| password  | String  | Desired password of the user          | Required |
| email     | String  | Email of the user                     | Required |

### _Example Request_
```Javascript
let boardData = {
    "token": 0000,
    "password":"My Desired Password",
    "email":"myemail@domain.com"
};

let formData = new FormData();
formData.append("token", boardData.token);
formData.append("password", boardData.password);
formData.append("email", boardData.email);

fetch('http://localhost:3000/api/v1/users/changePassword', {
    method: 'post',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                          |
|-----------|---------|------------------------------------------------------|
| success   | boolean | Status indicating if the password was updated or not |
| message   | String  | Description of the status                            |

### _Example Response_
```json
{
  "status": true,
  "message": "Password Reset Successfully, You can now login with new credentials"
}
```

***

## Forgot Password
Request for password change if password is forgotten

### Authentication
None

### URL
`GET /api/v1/users/forgotPassword`

### Request Form Data
| Parameter | Type    | Description                           | Requirement Type |
|-----------|---------|---------------------------------------| --- |
| email     | String  | Email of the user                     | Required |

### _Example Request_
```Javascript
let boardData = {
    "email":"myemail@domain.com"
};

let formData = new FormData();
formData.append("email", boardData.email);

fetch('http://localhost:3000/api/v1/users/forgotPassword', {
    method: 'get',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                          |
|-----------|---------|------------------------------------------------------|
| success   | boolean | Status indicating if the password was updated or not |
| message   | String  | Description of the status                            |

### _Example Response_
```json
{
  "success": true,
  "message": "Email Sent Successfully"
}
```