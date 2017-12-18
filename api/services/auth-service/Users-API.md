Users API intended for managing users

### API Resources

| Endpoint              | Supported HTTP methods   |
|:----------------------|:-------------------------|
|[api/auth/users](#resource-uri-apiauthusers)|[GET](#http-get), [POST](#http-post)|
|[api/auth/users/{id}](#resource-uri-apiauthusersid)|[PUT](#http-put)|
|[api/auth/users/{id}/enabled](#resource-uri-apiauthusersidenabled)|[PATCH](#http-patch)|


## Resource URI: `api/auth/users`

### HTTP GET

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | get_users_list           |
| Handler               | src/user/list.list       |
| Responsibility        | Return list of all users |
| Authorisation required| Yes                      |


#### Example
##### Request:

```bash
curl --request GET \
     --url https://<Your Domain>/<Stage>/api/auth/users \
     --header <Authentication Token> \
     --header 'content-type: application/json'
```

##### Response:

```json
[
   {
      "id": "a79daef7-b442-469a-b4aa-e39fa6f08444",
      "email": "user1@example.com",
      "username": "6b005f80-cc86-11e7-aead-19ff9b7a469a",
      "isAdmin": false,
      "enabled": true,
      "_rev": 2
   }
]
```

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | create_user              |
| Handler               | src/user/create.create   |
| Responsibility        | Create a new user        |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "email": "user@example.com",
    "isAdmin": true
}
```

##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/auth/users \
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
    "isAdmin": true,
    "enabled": true,
    "_rev": 0
}
```

## Resource URI: `api/auth/users/{id}`

### HTTP PUT

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | update_user              |
| Handler               | src/user/update.update   |
| Responsibility        | Update a user            |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "email": "user@example.com",
    "isAdmin": false
}
```

##### Request:
```bash
curl --request PUT \
     --url https://<Your Domain>/<Stage>/api/auth/users/user-id \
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

## Resource URI: `api/auth/users/{id}/enabled`

### HTTP PATCH

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | update_user_status       |
| Handler               | src/user/update_status.handler|
| Responsibility        | Change user status       |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "enabled": false
}
```

##### Request:
```bash
curl --request PATCH \
     --url https://<Your Domain>/<Stage>/api/auth/users/user-id/enabled \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{}
```
