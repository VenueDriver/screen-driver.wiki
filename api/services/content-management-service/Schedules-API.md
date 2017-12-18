Schedules API intended for managing the time, when setting should be applied.

### API Resources

| Endpoint              | Supported HTTP methods   |
|:----------------------|:-------------------------|
|[api/schedules](#resource-uri-apischedules)|[GET](#http-get), [POST](#http-post)|
|[api/schedules/{id}](#resource-uri-apischedulesid)|[PUT](#http-put), [DELETE](#http-delete)|


## Resource URI: `api/schedules`

### HTTP GET

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | get_schedules_list          |
| Handler               | src/schedule/list.list      |
| Responsibility        | Return list of all schedules|
| Authorisation required| No                          |

#### Example
##### Request:
```bash
curl --request GET \
     --url https://<Your Domain>/<Stage>/api/schedules \
     --header 'content-type: application/json'
```

##### Response:

```json
[
    {
        "id": "639ded70-cebb-11e7-8f9b-bd873de6cc89",
        "settingId": "4fd27bd0-cebb-11e7-9df4-19bbe9f928c1",
        "eventCron": "0 0 8 28 DEC * 2017",
        "endEventCron": "0 30 21 29 DEC * 2017",
        "periodicity": "ONE_TIME",
        "enabled": true,
        "_rev": 16
    },
    {
        "id": "fc12ef80-bf14-11e7-85b1-1b4f6d8197c2",
        "settingId": "c615fb70-bf14-11e7-9c67-f911f7de7ded",
        "eventCron": "0 0 12 * * SUN,MON,TUE,WED,THU,FRI,SAT",
        "endEventCron": "0 0 14 * * SUN,MON,TUE,WED,THU,FRI,SAT",
        "periodicity": "REPEATABLE",
        "enabled": true,
        "_rev": 8
    }
]
```

### HTTP POST

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | create_schedule           |
| Handler               | src/schedule/create.create|
| Responsibility        | Create a new schedule     |
| Authorisation required| Yes                       |

#### Example
##### Request body:
```json
{
    "enabled": true,
    "eventCron": "0 0 8 * * SUN,FRI",
    "endEventCron": "0 0 10 * * SUN,FRI",
    "settingId": "c615fb70-bf14-11e7-9c67-f911f7de7ded",
    "periodicity": "REPEATABLE"
}
```
##### Request:
```bash
curl --request POST \
     --url https://<Your Domain>/<Stage>/api/schedules \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "84d27c30-db46-11e7-889a-695a9f18ed42",
    "settingId": "c615fb70-bf14-11e7-9c67-f911f7de7ded",
    "eventCron": "0 0 8 * * SUN,FRI",
    "endEventCron": "0 0 10 * * SUN,FRI",
    "periodicity": "REPEATABLE",
    "enabled": true,
    "_rev": 0
}
```

## Resource URI: `api/schedules/{id}`

### HTTP PUT

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | update_schedule          |
| Handler               | src/schedule/update.update|
| Responsibility        | Update schedule          |
| Authorisation required| Yes                      |

#### Example
##### Request body:
```json
{
    "id": "396c9320-db46-11e7-889a-695a9f18ed42",
    "settingId": "c615fb70-bf14-11e7-9c67-f911f7de7ded",
    "eventCron": "0 0 8 * * SUN,MON,FRI",
    "endEventCron": "0 0 13 * * SUN,MON,FRI",
    "periodicity": "REPEATABLE",
    "enabled": true,
    "_rev": 0
}
```
##### Request:
```bash
curl --request PUT \
     --url https://<Your Domain>/<Stage>/api/schedules/396c9320-db46-11e7-889a-695a9f18ed42 \
     --header <Authentication Token> \
     --header 'content-type: application/json' \
     --data <Request Body>
```

##### Response:
```json
{
    "id": "396c9320-db46-11e7-889a-695a9f18ed42",
    "settingId": "c615fb70-bf14-11e7-9c67-f911f7de7ded",
    "eventCron": "0 0 8 * * SUN,MON,FRI",
    "endEventCron": "0 0 13 * * SUN,MON,FRI",
    "periodicity": "REPEATABLE",
    "enabled": true,
    "_rev": 1
}
```


### HTTP DELETE

| Property              | Value                    |
|-----------------------|--------------------------|
| Lambda name           | delete_schedule          |
| Handler               | src/schedule/delete.delete|
| Responsibility        | Delete schedule          |
| Authorisation required| Yes                      |

#### Example

##### Request:
```bash
curl --request DELETE \
     --url https://<Your Domain>/<Stage>/api/schedules/396c9320-db46-11e7-889a-695a9f18ed42 \
     --header <Authentication Token> \
     --header 'content-type: application/json'
```

##### Response:
```
Status: 200 OK
```
