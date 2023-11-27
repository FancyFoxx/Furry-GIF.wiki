# User

Person utilizing the library of Gifs via Telegram.

### JSON Example

```json
{
	"id": 69,
	"firstName": "Pink",
	"lastName": "Panther",
	"username": "pinkas_pantheras",
	"role": "administrator",
	"disabled": false,
	"sfwMode": false,
	"createdAt": "1963-12-18 10:09:30",
	"updatedAt": "2010-03-07 20:55:17"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**id** | `Integer<int64>` | Unique identifier for the given user on Telegram.<br /><br />`>= 1`<br />Example: `69` | **!**
**firstName** | `String` | User's first name.<br /><br />`<= 256 characters`<br />Example: `Pink` | **!**
**lastName** | `String` | User's last name.<br /><br />`<= 256 characters`<br />Example: `Panther` |
**username** | `String` | User's username on Telegram.<br /><br />`<= 256 characters`<br />Example: `pinkas_pantheras` |
**role** | `String<enum>` | Permissions role.<br /><br />Allowed values:<ul><li>`user`</li><li>`moderator`</li><li>`administrator`</li></ul> | **!**
**disabled** | `Boolean` | Disabled status of account.<br /><br />Default: `false` | **!**
**sfwMode** | `String` | Content view mode.<br /><br />Default: `true` | **!**
**createdAt** | `String<date-time>` | Date and time the user first utilized the library of gifs.<br /><br />Example: `1963-12-18 10:09:30` | **!**
**updatedAt** | `String<date-time>` | Date and time the user last utilized the library of gifs.<br /><br />Example: `2010-03-07 20:55:17` |
