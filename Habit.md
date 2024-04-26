## Create Habit
Created Habits based on provided params

### Authentication
None

### URL
`POST /api/v1/habits`

### Request Form Data
| Parameter |   Type  | Description                              | Requirement Type |
| --- | --- |------------------------------------------| --- |
| user_id | integer | ID of the user creating the habit.       | Required |
| name | string | Desired name of the habit being created. | Required |

### _Example Request_
```Javascript
let boardData = {
    "name": "My Habit name",
    "userId": "user_id",
    "frequency": {
        "type": "custom",
        "customDays": ["mon", "wed", "fri"]
    },
    "notifications": [{
        "enabled": true,
        "time": "09:00"
    },{
        "enabled": true,
        "time": "19:00"
    }]
};

let formData = new FormData();
formData.append("name", boardData.name);
formData.append("userId", boardData.userId);

formData.append("frequency[type]", boardData.frequency.type);
formData.append("frequency[customDays][]", boardData.frequency.customDays[0]);
formData.append("frequency[customDays][]", boardData.frequency.customDays[1]);
formData.append("frequency[customDays][]", boardData.frequency.customDays[2]);

boardData.notifications.forEach((notification, index) => {
    formData.append(`notifications[${index}][enabled]`, notification.enabled);
    formData.append(`notifications[${index}][time]`, notification.time);
});

fetch(`http://localhost:3000/api/v1/habits`, {
    method: 'post',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                       |
|-----------|---------|---------------------------------------------------|
| status    | boolean | Status indicating if the habit was created or not |
| data      | Object  | Habit with the id of the habit                    |
| message   | String  | Description of the status                         |

### _Example Response_
```json
{
	"status": true,
	"data": {
		"name": "My Habit name",
		"frequency": {
			"type": "custom",
			"customDays": [
				"mon",
				"wed",
				"fri"
			],
			"_id": "frequency_id"
		},
		"notifications": [
			{
				"enabled": true,
				"time": "09:00",
				"_id": "notification_id"
			},
			{
				"enabled": true,
				"time": "19:00",
				"_id": "notification_id"
			}
		],
		"owner": "owner_id",
		"_id": "habit_id",
		"__v": 0
	},
	"message": "Habit Created Successfully"
}
```

***

## Update Habit
Updates specific habit

### Authentication
None

### URL
`PATCH /api/v1/habits/:id`

### Request Form Data
| Parameter     | Type   | Description                                       | Requirement Type |
|---------------|--------|---------------------------------------------------| --- |
| name          | String | Desired name of the board habit updated.          | Required |
| frequency     | Object | Desired frequency of the habit being updated.     | Required |
| notifications | Object | Desired notifications of the habit being created. | Required |

### _Example Request_
```Javascript
let boardData = {
    "name": "My Desired habit name",
    "frequency": {
        "type": "custom",
        "customDays": ["mon", "wed", "fri"]
    },
    "notifications": [{
        "enabled": true,
        "time": "19:00"
    }]
};

let formData = new FormData();
formData.append("name", boardData.name);

formData.append("frequency[type]", boardData.frequency.type);
formData.append("frequency[customDays][]", boardData.frequency.customDays[0]);
formData.append("frequency[customDays][]", boardData.frequency.customDays[1]);
formData.append("frequency[customDays][]", boardData.frequency.customDays[2]);

boardData.notifications.forEach((notification, index) => {
    formData.append(`notifications[${index}][enabled]`, notification.enabled);
    formData.append(`notifications[${index}][time]`, notification.time);
});

fetch(`http://localhost:3000/api/v1/habits/<habit_id>`, {
    method: 'patch',
    body: formData
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                       |
|-----------|---------|---------------------------------------------------|
| status    | boolean | Status indicating if the habit was updated or not |
| data      | Object  | Habit with the id of the habit                    |
| message   | String  | Description of the status                         |

### _Example Response_
```json
{
  "status": true,
  "message": "Habit updated successfully",
  "data": {
    "_id": "habit_id",
    "name": "Updated haibt name",
    "frequency": {
      "type": "custom",
      "customDays": [
        "mon",
        "wed",
        "fri"
      ],
      "_id": "frequency_id"
    },
    "notifications": [
      {
        "enabled": true,
        "time": "09:00",
        "_id": "notification_id"
      },
      {
        "enabled": true,
        "time": "19:00",
        "_id": "notification_id"
      }
    ],
    "owner": "owner_id",
    "__v": 4
  }
}
```

***

## Update Habit
Delete specific habit

### Authentication
None

### URL
`GET /api/v1/habits/user/:userId`

### Request Form Data
| Parameter | Type    | Description                               | Requirement Type |
|-----------|---------|-------------------------------------------| --- |
| userId    | integer | ID of user whose habits will be retrieved | Required |

### _Example Request_
```Javascript
fetch(`http://localhost:3000/api/v1/habits/user/<user_id>`, {
    method: 'get'
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                       |
|-----------|---------|---------------------------------------------------|
| status    | boolean | Status indicating if the habit was updated or not |
| data      | object  | Includes habits of specific user                  |
| message   | String  | Description of the status                         |

### _Example Response_
```json
{
  "status": true,
  "data": [
    {
      "_id": "habit_id",
      "name": "Habit name",
      "frequency": {
        "type": "custom",
        "customDays": [
          "mon",
          "wed",
          "fri"
        ],
        "_id": "frequency_id"
      },
      "notifications": [
        {
          "enabled": true,
          "time": "09:00",
          "_id": "notification_id"
        },
        {
          "enabled": true,
          "time": "19:00",
          "_id": "notification_id"
        }
      ],
      "owner": "owner_id",
      "__v": 4
    }
  ],
  "message": "Habits fetched successfully"
}
```

***

## Update Habit
Delete specific habit

### Authentication
None

### URL
`DELETE /api/v1/habits/:id`

### Request Form Data
| Parameter | Type    | Description               | Requirement Type |
|-----------|---------|---------------------------| --- |
| habitId   | integer | ID of habit to be deleted | Required |

### _Example Request_
```Javascript
fetch(`http://localhost:3000/api/v1/habits/<habit_id>`, {
    method: 'delete'
}).then(response => response.json())
  .then(json => ...);
```

### Response Parameters
| Parameter | Type    | Description                                       |
|-----------|---------|---------------------------------------------------|
| status    | boolean | Status indicating if the habit was updated or not |
| message   | String  | Description of the status                         |

### _Example Response_
```json
{
  "status": true,
  "message": "Habit deleted successfully"
}
```

***
