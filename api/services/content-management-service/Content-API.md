Content API intended for work with content URLs and their user-friendly names

### API Resources

| Endpoint              | Supported HTTP methods   |
|:----------------------|:-------------------------|
|[api/content](#resource-uri-apicontent)|[GET](#http-get), [POST](#http-post)|


## Resource URI: `api/content`

### HTTP GET

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | get_content_list         |
| Handler               | src/content/list.list    |
| Responsibility        | Return list of all URLs  |
| Authorisation required| No                       |

#### Example
##### Request:
```bash
curl --request GET \
     --url https://<Your Domain>/<Stage>/api/content \
     --header 'content-type: application/json'
```

##### Response:

```json

[
    {
        "id": "5d592920-cebb-11e7-8412-27a3d77ad0a3",
        "url": "https://example.com",
        "short_name": "Example"
    }
]
```

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | create_content           |
| Handler               | src/content/create.create|
| Responsibility        | Create a new content     |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "short_name": "Example",
    "url": "https://example.com"
}
```
##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/content \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "83870720-da9b-11e7-b8d4-2b9e0a53fc42",
    "short_name": "Example",
    "url": "https://example.com"
}
```
