Profile API intended for managing user profile: perform email changing, password resetting

### API Resources

| Endpoint              | Supported HTTP methods   |
|:----------------------|:-------------------------|
|[api/auth/profile](#resource-uri-apiauthprofile)| PUT |
|[api/auth/profile/change_password](#resource-uri-apiauthprofilechange_password)| POST |
|[api/auth/profile/password/reset](#resource-uri-apiauthprofilepasswordreset)| POST |
|[api/auth/profile/password/reset/confirm](#resource-uri-apiauthprofilepasswordresetconfirm)| POST |


## Resource URI: `api/auth/profile`

### HTTP PUT

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | edit_user_profile        |
| Handler               | src/profile/profile.edit |
| Responsibility        | Update user email        |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "email": "user@example.com"
}
```

##### Request:
```bash
curl --request PUT \
     --url https://<Your Domain>/<Stage>/api/auth/profile \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "c451ea70-a09f-47f8-a362-ab8430b36e50",
    "email": "user@example.com",
    "username": "4f826170-e42f-11e7-a142-c9639c8c1a70",
    "isAdmin": false,
    "enabled": true,
    "_rev": 0
}
```

## Resource URI: `api/auth/profile/change_password`

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | change_password          |
| Handler               | src/profile/profile.changePassword|
| Responsibility        | Change user password     |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "accessToken": "<Access Token>",
    "password": "current_password1",
    "newPassword": "new_password1"
}
```

##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/auth/profile/change_password \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```
Status: 200
```

## Resource URI: `api/auth/profile/password/reset`

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | reset_password           |
| Handler               | src/profile/password.reset|
| Responsibility        | Send reset password email|
| Authorisation required| No                      |

#### Example
##### Request body:
```json
{
    "email": "user@example.com"
}
```

##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/auth/profile/password/reset \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
   "CodeDeliveryDetails": {
      "Destination": "u***@e***.com",
      "DeliveryMedium": "EMAIL",
      "AttributeName": "email"
   }
}
```

## Resource URI: `api/auth/profile/password/reset/confirm`

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | confirm_reset_password   |
| Handler               | src/profile/password.confirmReset|
| Responsibility        | Password reset confirmation|
| Authorisation required| No                      |

#### Example
##### Request body:
```json
{
    "password": "newpassword2",
    "userId": "6a80fc42-062d-4c75-87ca-0c0c6f3f2a1b",
    "verificationCode": "596435"
}
```

##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/auth/profile/password/reset/confirm \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```
Status: 200
```

