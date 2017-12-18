Settings API intended for mapping physical devices (screens, screen groups and all screens in venue)
with content, which should be displayed.

### API Resources

| Endpoint              | Supported HTTP methods   |
|:----------------------|:-------------------------|
|[api/settings](#resource-uri-apisettings)|[GET](#http-get), [POST](#http-post)|
|[api/settings/{id}](#resource-uri-apisettingsid)|[PUT](#http-put), [DELETE](#http-delete)|


## Resource URI: `api/settings`

### HTTP GET

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | get_settings_list        |
| Handler               | src/setting/list.list    |
| Responsibility        | Return list of all settings|
| Authorisation required| No                       |

#### Example
##### Request:
```bash
curl --request GET \
     --url https://<Your Domain>/<Stage>/api/settings \
     --header 'content-type: application/json'
```

##### Response:

```json

{
    "settings": [
        {
            "id": "4fd27bd0-cebb-11e7-9df4-19bbe9f928c1",
            "priority": "9a0a758a",
            "name": "July the 4th",
            "enabled": true,
            "forciblyEnabled": false,
            "_rev": 2,
            "config": {
                "<screen_id>": "<content_id>",
                "203ee7e0-ceb7-11e7-aaa7-85a989d96d36": "5d592920-cebb-11e7-8412-27a3d77ad0a3",
                "cd95afa0-d911-11e7-ba25-f17047ae6151": "83870720-da9b-11e7-b8d4-2b9e0a53fc42"
            }
        }
    ],
    "priorityTypes": [
        {
            "id": "ef48d7d3",
            "name": "Persistent"
        },
        {
            "id": "1d7c6369",
            "name": "Periodical"
        },
        {
            "id": "9a0a758a",
            "name": "Occasional"
        }
    ]
}
```

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | create_setting           |
| Handler               | src/setting/create.create|
| Responsibility        | Create a new setting     |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "name": "New Year",
    "enabled": true,
    "forciblyEnabled": false,
    "priority": "ef48d7d3",
    "config": {
        "<screen_id>": "<content_id>"
    }
}
```
##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/settings \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "7a0ba570-db36-11e7-8767-8d3270df2907",
    "name": "New Year",
    "enabled": true,
    "forciblyEnabled": false,
    "priority": "ef48d7d3",
    "config": {"<screen_id>": "<content_id>"},
    "_rev": 0
}
```

## Resource URI: `api/settings/{id}`

### HTTP PUT

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | update_setting           |
| Handler               | src/settings/update.update|
| Responsibility        | Update setting           |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "id": "18b65950-db36-11e7-8767-8d3270df2907",
    "enabled": false,
    "forciblyEnabled": false,
    "priority": "ef48d7d3",
    "name": "New Year Party",
    "_rev": 0,
    "config": {
        "84708ff0-bf14-11e7-a1d0-892f083250cb": "5b4ba440-d8df-11e7-9cfa-7d86819ba825"
    }
}
```
##### Request:
```bash
curl --request PUT \
     --url https://<Your Domain>/<Stage>/api/settings/18b65950-db36-11e7-8767-8d3270df2907 \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "18b65950-db36-11e7-8767-8d3270df2907",
    "enabled": false,
    "forciblyEnabled": false,
    "priority": "ef48d7d3",
    "name": "New Year Party",
    "_rev": 1,
    "config": {
        "84708ff0-bf14-11e7-a1d0-892f083250cb": "5b4ba440-d8df-11e7-9cfa-7d86819ba825"
    }
}
```


### HTTP DELETE

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | delete_setting           |
| Handler               | src/setting/delete.delete|
| Responsibility        | Delete setting           |
| Authorisation required| Yes                      |

#### Example

##### Request:
```bash
curl --request DELETE \
     --url https://<Your Domain>/<Stage>/api/settings/18b65950-db36-11e7-8767-8d3270df2907 \
     --header <Authentication Token> \
     --header 'content-type: application/json'
```

##### Response:
```
Status: 200 OK
```
