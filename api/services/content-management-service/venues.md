Venues API intended for work with location hierarchy (venues/screen groups/screens)

### API Resources

[api/venues](#resource-uri-apivenues)

api/venues/{id}/screen_groups/{group_id}

api/venues/{id}/screen_groups/{group_id}/screens/{screen_id}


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
```
{
    "id": "9e028eb0-d8fe-11e7-9bde-e16d945fa63f",
    "name": "My restaurant",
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
    ],
    "_rev": 0
}
```

