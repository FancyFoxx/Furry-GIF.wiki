# Gif

Animation stored on Telegram.

### JSON Example

```json
{
	"fileId": "Ab12EfG3Ijk4M5OP67ST89wxYZ98Cd76g-IJK6mn02jp26IGAAN_pQABTXWReWH8EYHXGQQ",
	"fileUniqueId": "AbCD1FG3ijKLm4",
	"width": 360,
	"height": 480,
	"duration": 8,
	"fileName": "animation.mp4",
	"mimeType": "video/mp4",
	"fileSize": 420621,
	"thumbFileId": "QQGXHYE8HWeRWXTBAQp_NAAGI62pj20nm6KJI-g67dC89ZYxw98TS76PO5M4kjI3GfE21bA",
	"thumbFileUniqueId": "4mLKji3GF1DCbA",
	"thumbWidth": 180,
	"thumbHeight": 240,
	"thumbFileSize": 12620,
	"rating": "mature",
	"uploadedBy": {"@type": "User"},
	"approvedBy": {"@type": "User"},
	"tags": [ {"@type": "Tag"} ],
	"sources": [ {"@type": "Source"} ],
	"createdAt": "2024-01-01 13:45:56",
	"updatedAt": "2024-01-15 09:18:27"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**fileId** | `String` | Identifier for this file, which can be used to download or reuse the file from Telegram's servers.<br /><br />`<= 256 characters`<br />Example: `Ab12EfG3Ijk4M5OP67ST89wxYZ98Cd76g-IJK6mn02jp26IGAAN_pQABTXWReWH8EYHXGQQ` | **!**
**fileUniqueId** | `String` | Unique identifier for this file, which is supposed to be the same over time and for different bots. Can't be used to download or reuse the file from Telegram's servers.<br /><br />`<= 256 characters`<br />Example: `AbCD1FG3ijKLm4` | **!**
**width** | `Integer<int32>` | Animation width in pixels.<br /><br />`>= 1`<br />Example: `360` | **!**
**height** | `Integer<int32>` | Animation height in pixels.<br /><br />`>= 1`<br />Example: `480` | **!**
**duration** | `Integer<int32>` | Duration of the animation in seconds.<br /><br />`>= 1`<br />Example: `8` | **!**
**fileName** | `String` | Original animation filename as defined by sender.<br /><br />`<= 256 characters`<br />Example: `animation.mp4` |
**mimeType** | `String` |  MIME type of the file.<br /><br />`<= 256 characters`<br />Example: `video/mp4.` |
**fileSize** | `Integer<int64>` | File size in bytes.<br /><br />`>= 1`<br />Example: `420621`<br /> |
**thumbFileId** | `String` | Identifier for thumbnail file of the animation, which can be used to download or reuse the thumbnail file from Telegram's servers.<br /><br />`<= 256 characters`<br />Example: `QQGXHYE8HWeRWXTBAQp_NAAGI62pj20nm6KJI-g67dC89ZYxw98TS76PO5M4kjI3GfE21bA` | **!**
**thumbFileUniqueId** | `String` | Unique identifier for thumbnail file of the animation, which is supposed to be the same over time and for different bots. Can't be used to download or reuse the thumbnail file from Telegram's servers.<br /><br />`<= 256 characters`<br />Example: `4mLKji3GF1DCbA` | **!**
**thumbWidth** | `Integer<int32>` | Thumbnail photo width in pixels.<br /><br />`>= 1`<br />Example: `180` | **!**
**thumbHeight** | `Integer<int32>` | Thumbnail photo height in pixels.<br /><br />`>= 1`<br />Example: `240` | **!**
**thumbFileSize** | `Integer<int64>` | Thumbnail file size in bytes.<br /><br />`>= 1`<br />Example: `12620`<br /> |
**rating** | `String<enum>` | Content rating for the animation.<br /><br />Allowed values:<ul><li>`safe`</li><li>`explicit`</li></ul> |
**uploadedBy** | [[User]] | User who uploaded the animation. | **!**
**approvedBy** | [[User]] | User who approved the animation. |
**createdAt** | `String<date-time>` | Date and time the animation was added to the library of Gifs.<br /><br />Example: `2024-01-01 13:45:56 ` | **!**
**updatedAt** | `String<date-time>` | Date and time the animation last had its properties updated.<br /><br />Example: `2024-01-15 09:18:27 ` |
