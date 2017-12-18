Venues API intended for work with location hierarchy (venues/screen groups/screens)

### API Resources

| Endpoint              | Supported HTTP methods   |
|:----------------------|:-------------------------|
|[api/venues](#resource-uri-apivenues)|[GET](#http-get), [POST](#http-post)|
|[api/venues/{id}](#resource-uri-apivenuesid)|[PUT](#http-put), [DELETE](#http-delete)|
|[api/venues/{id}/screen_groups/{group_id}](#resource-uri-apivenuesidscreen_groupsgroup_id)|[DELETE](#http-delete-1)|
|[api/venues/{id}/screen_groups/{group_id}/screens/{screen_id}](#resource-uri-apivenuesidscreen_groupsgroup_idscreensscreen_id)|[DELETE](#http-delete-1)|


## Resource URI: `api/venues`

### HTTP GET

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | get_venues_list          |
| Handler               | src/venues/list.list     |
| Responsibility        | Return list of all venues|
| Authorisation required| No                       |

#### Example
##### Request:
```bash
curl --request GET \
     --url https://<Your Domain>/<Stage>/api/venues \
     --header 'content-type: application/json'
```

##### Response:

```json

[
    {
        "id": "84708ff0-bf14-11e7-a1d0-892f083250cb",
        "name": "My Restaurant",
        "_rev": 17,
        "screen_groups":[
            {
                "name": "Touch",
                "id": "203ee7e0-ceb7-11e7-aaa7-85a989d96d36",
                "screens": [
                    {
                        "name": "A",
                        "id": "98d55b60-bf14-11e7-aa48-0726560101c1"
                    }
                ]
            }
        ]
    }
]
```

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | create_venue             |
| Handler               | src/venues/create.create |
| Responsibility        | Create a new venue (with screen groups and screens)|
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "name": "My restaurant",
    "screen_groups": [
        {
            "name": "Touch",
            "screens": [
                {
                    "name": "A"
                }
            ]
        }
    ]
}
```
##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/venues \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "9e028eb0-d8fe-11e7-9bde-e16d945fa63f",
    "name": "My restaurant",
    "_rev": 0,
    "screen_groups": [
        {
            "id": "9e13ccc0-d8fe-11e7-9bde-e16d945fa63f",
            "name": "Touch",
            "screens": [
                {
                    "name": "A",
                    "id": "9e13ccc1-d8fe-11e7-9bde-e16d945fa63f"
                }
            ]
        }
    ]
}
```

## Resource URI: `api/venues/{id}`

### HTTP PUT

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | update_venue             |
| Handler               | src/venues/update.update |
| Responsibility        | Update venue (screen group and screens|
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "id": "84708ff0-bf14-11e7-a1d0-892f083250cb",
    "name": "My restaurant",
    "_rev": 0,
    "screen_groups": [
        {
            "name": "Touch",
            "screens": [
                {
                    "name": "B"
                }
            ]
        }
    ]
}
```
##### Request:
```bash
curl --request PUT \
     --url https://<Your Domain>/<Stage>/api/venues/9e028eb0-d8fe-11e7-9bde-e16d945fa63f \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "9e028eb0-d8fe-11e7-9bde-e16d945fa63f",
    "name": "My restaurant",
    "_rev": 1,
    "screen_groups": [
        {
            "id": "cd958890-d911-11e7-ba25-f17047ae6151",
            "name": "Touch",
            "screens": [
                {
                    "name": "B",
                    "id": "cd95afa0-d911-11e7-ba25-f17047ae6151"
                }
            ]
        }
    ]
}
```

### HTTP DELETE

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | delete_venue             |
| Handler               | src/venues/delete.delete |
| Responsibility        | Delete venue             |
| Authorisation required| Yes                      |

#### Example

##### Request:
```bash
curl --request DELETE \
     --url https://<Your Domain>/<Stage>/api/venues/9e028eb0-d8fe-11e7-9bde-e16d945fa63f \
     --header <Authentication Token> \
     --header 'content-type: application/json'
```

##### Response:
```
Status: 200 OK
```

## Resource URI: `api/venues/{id}/screen_groups/{group_id}`

### HTTP DELETE

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | delete_screen_group                   |
| Handler               | src/venues/delete_screen_group.delete |
| Responsibility        | Delete screen group in venue          |
| Authorisation required| Yes                                   |

#### Example

##### Request:
```bash
curl --request DELETE \
     --url https://<Your Domain>/<Stage>/api/venues/<venue_id>/screen_groups/<group_id> \
     --header <Authentication Token> \
     --header 'content-type: application/json'
```

##### Response:
```
Status: 200 OK
```

## Resource URI: `api/venues/{id}/screen_groups/{group_id}/screens/{screen_id}`

### HTTP DELETE

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | delete_screen                         |
| Handler               | src/venues/delete_screen.delete       |
| Responsibility        | Delete screen                         |
| Authorisation required| Yes                                   |

#### Example

##### Request:
```bash
curl --request DELETE \
     --url https://<Your Domain>/<Stage>/api/venues/<venue_id>/screen_groups/<group_id>/screens/<screen_id> \
     --header <Authentication Token> \
     --header 'content-type: application/json'
```

##### Response:
```
Status: 200 OK
```
