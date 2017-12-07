
All DynamoDB streams listen for changes in the appropriate table and trigger the pusher event.
Kiosk should listen this events and change the content according to this changes.

### Links
[Settings Stream](#settings)

[Schedule Stream](#schedule)

## Settings

| Property              | Value                    |
|:----------------------|:-------------------------|
| Lambda name           | handle_settings_stream   |
| Handler               | src/**setting**/stream/stream_handler.handleEvent|
| Table                 | settings                 |
| Pusher chanel         | screens                  |
| Pusher event          | setting_updated          |
| Sent data             | Settings, content, priority types, venues|

#### Pusher message example
```json
{
  "message": {
    "settings": [
      {
        "id": "4fd27bd0-cebb-11e7-9df4-19bbe9f928c1",
        "name": "July the 4th",
        "priority": "9a0a758a",
        "enabled": true,
        "forciblyEnabled": false,
        "_rev": 65,
        "config": {
          "203ee7e0-ceb7-11e7-aaa7-85a989d96d36": "5d592920-cebb-11e7-8412-27a3d77ad0a3",
          "cd95afa0-d911-11e7-ba25-f17047ae6151": "83870720-da9b-11e7-b8d4-2b9e0a53fc42",
          "be1b34c0-d112-11e7-bd9c-6dabe28d404d": "5d592920-cebb-11e7-8412-27a3d77ad0a3"
        },
      }
    ],
    "content": [
      {
        "id": "5d592920-cebb-11e7-8412-27a3d77ad0a3",
        "url": "https://example.com/sandwiches",
        "short_name": "Sandwich menu"
      },
      {
        "id": "83870720-da9b-11e7-b8d4-2b9e0a53fc42",
        "url": "https://example.com/drinks",
        "short_name": "Drinks"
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
    ],
    "venues": [
      {
        "id": "84708ff0-bf14-11e7-a1d0-892f083250cb",
        "name": "Example Venue",
        "_rev": 16,
        "screen_groups": [
          {
            "id": "98d55b60-bf14-11e7-aa48-0726560101c1",
            "name": "Touch Screens",
            "screens": [
              {
                "id": "203ee7e0-ceb7-11e7-aaa7-85a989d96d36",
                "name": "A",
              },
              {
                "id": "be1b34c0-d112-11e7-bd9c-6dabe28d404d",
                "name": "B",
              }
            ]
          }
        ]
      }
    ]
  }
}
```

## Schedule

| Property              | Value                    |
|:----------------------|:-------------------------|
| Lambda name           | handle_schedules_stream  |
| Handler               | src/**schedule**/stream/stream_handler.handleEvent|
| Table                 | schedules                |
| Pusher chanel         | screens                  |
| Pusher event          | schedule_updated         |
| Sent data             | Nothing                  |

#### Pusher message example
```
{
  "message": {}
}
```