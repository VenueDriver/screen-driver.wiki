Auth API intended for handling authentication requests such as sign in, sign out, and token refresh

### API Resources

| Endpoint              | Supported HTTP methods   |
|:----------------------|:-------------------------|
|[api/auth/sign_in](#resource-uri-apiauthsign_in)| POST |
|[api/auth/sign_out](#resource-uri-apiauthsign_out)| POST |
|[api/auth/token/refresh](#resource-uri-apiauthtokenrefresh)| POST |


## Resource URI: `api/auth/sign_in`

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | sign_in                  |
| Handler               | src/auth/sign_in.handler |
| Responsibility        | Handle user sign in operation|
| Authorisation required| No                       |

#### Example
##### Request body:
```json
{
    "email": "user@example.com",
    "password": "password1"
}
```

##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/auth/sign_in \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "token": "Bearer <ID Token>",
    "accessToken": "<Access Token>",
    "refreshToken": "<Refresh Token>"
}
``` 

## Resource URI: `api/auth/sign_out`

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | sign_out                 |
| Handler               | src/auth/sign_out.handler|
| Responsibility        | Handle user sign in operation|
| Authorisation required| No                       |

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
     --url https://<Your Domain>/<Stage>/api/auth/sign_out \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{}
``` 

## Resource URI: `api/auth/token/refresh`

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | refresh_token            |
| Handler               | src/auth_token/auth_token.refresh|
| Responsibility        | Refresh ID token and access token when they expired|
| Authorisation required| No                       |

#### Example
##### Request body:
```json
{
    "refreshToken": "<Refresh Token>"
}
```

##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/auth/token/refresh \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "token": "Bearer <ID Token>",
    "accessToken": "<Access Token>"
}
``` 

