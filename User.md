### register
 - POST /user/{method}

 method: 
 - `1`: đăng kí bình thường.
 - `2`: đăng kí qua google.
 - body:
```
{
"phone":"01663036577",
"name":"test",
"accountType":2,
"password":"password", --> empty nếu method = 2
"email":"test@gmail.com"
}
```
 - response:
 1. 201: phone tồn tại.
 1. 202: email tồn tại.
 2. 200: success.

### login
 - POST /user/login/{loginMethod}
 loginMethod: 
 - `1`: đăng nhập bình thường.
 - `2`: đăng nhập qua google.
 - body:
```
{
"phone":"01663036577", --> optional nếu email available
"password":"password", --> empty nếu method = 2
"email":"test@gmail.com" --> optional nếu phone available
}
```
- Response:
```
{
"phone":"01663036577",
"name":"name",
"email":"test@gmail.com",
"token":"..." -> JWT token
}
```
### Update Avatar
 - POST /user/v2/update/avatar
 - body (PLAIN TEXT): base 64 image

### changePassword
 - POST /user/v2/changePassword
 - body:
```
{
"password":"oldPassword",
"newPassword":"newPassword",
"verify":"verifyNewPassword"
}
```
 - response:
```
"code": {code},
"message":"message
```
{code}:
- 202: password không đúng.
- 203: server error.
- 200: success.
### Find Friend By Phone
 - POST /user/v2/find-user/{phone}
- response:
```
"userKey":"userKey",
"name":"name",
"isFriend":true,
"avatar":"base64"
```

### Add To Group
 - POST /user/v2/add-group/{friendId}/{roomKey}

### Get User Key
 - GET /user/v2/getUserkey
- response:
```
"key":"userKey"
```
### Check User By Phone
 - GET /user/check/{phone}
- response:`true` or `false`


### Get Friend List
 - POST /user/v2/get-friends
- response:

```
[
   {
     "roomKey":"roomKey",
     "roomName":"roomName",
     "avatar":"base64",
     "unread": 3 -> unread messages
     "userKey":"userKey",
     "isAccept":false          
   },
   {
     "roomKey":"roomKey",
     "roomName":"roomName",
     "avatar":"base64",
     "unread": 3 -> unread messages
     "userKey":"userKey",
     "isAccept":false   
   }
]
```

### addNote
 - POST /user/v2/add-note

### getUser
 - GET /user/v2/user-info
- reponse:

```
{
	"user": {
		"email": "thanpham@gmail.com",
		"dob": 0,
		"phone": "0981992102",
		"name": "Hoai Than",
		"create_time": 0,
		"image": "",
		"username": "",
		"address": "",
		"gender": "",
		"avatar": "",
		"userkey": "6196df7cef224a2b947f3af7ae9860c8"
	},
	"quizResultDetail": [
		{
			"resultDetail": {
				"hsk": 2,
				"test": 2,
				"score": 0,
				"rate": 0.0,
				"answers": [
					{
						"number": 1,
						"correctAnswer": "E",
						"userAnswer": ""
					},...
				],
				"listenRate": "0/15",
				"readRate": "0/20"
			},
			"questionDescription": [
				{
					"type": "1",
					"number": "1",
					"header": "<div class=\"qustion\"><div class=\"field-number\"></div> <div class=\"field-image\">  <img src=\"\" alt=\"\"> </div> <div class=\"field-audio\">  <audio controls=\"\" controlsList=\"nodownload\"> \r\n  <source src=\"http://103.92.29.71:8081/audios/BT/2/02-1 - Giáo trình chuẩn HSK 2 - Sách bài tập - question 1.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \r\n</audio>\r\n<div>\r\n   <button class=\"btn\" ><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\"  width=\"30px\" height=\"30px\"></button>\r\n   <button class=\"btn mr-4\" ><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button>\r\n</div> </div> <div class=\"text-justify field-subject\">  <p class=\"pinyin\"></p> </div></div>",
					"body": [
						{
							"number": "1",
							"header": "<div class=\"field-image\">  <img style=\"max-width: 100%;\" src=\"http://103.92.29.71:8081/images/BT/2/2.2.1.jpg\" alt=\"\"> </div> ",
							"value": {
								"A": "<div><i class=\"fa fa-check\"></i></div>",
								"B": "<div><i class=\"fa fa-times\"></i></div>"
							}
						}
					],
					"category": "NGHE",
					"listenContent": "医生说要住一个月，现在不能出院。"
				}, ...
			],
			"submitDate": "2021-05-15 10:36:29.0",
			"isPromote": false,
			"time": 5
		}
	],
	"testResultDetail": [
		{
			"resultDetail": {
				"hsk": 2,
				"test": 2,
				"score": 0,
				"rate": 0.0,
				"answers": [
					{
						"number": 1,
						"correctAnswer": "E",
						"userAnswer": ""
					},...
				],
				"listenRate": "0/15",
				"readRate": "0/20"
			},
			"questionDescription": [
				{
					"type": "1",
					"number": "1",
					"header": "<div class=\"qustion\"><div class=\"field-number\"></div> <div class=\"field-image\">  <img src=\"\" alt=\"\"> </div> <div class=\"field-audio\">  <audio controls=\"\" controlsList=\"nodownload\"> \r\n  <source src=\"http://103.92.29.71:8081/audios/BT/2/02-1 - Giáo trình chuẩn HSK 2 - Sách bài tập - question 1.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \r\n</audio>\r\n<div>\r\n   <button class=\"btn\" ><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\"  width=\"30px\" height=\"30px\"></button>\r\n   <button class=\"btn mr-4\" ><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button>\r\n</div> </div> <div class=\"text-justify field-subject\">  <p class=\"pinyin\"></p> </div></div>",
					"body": [
						{
							"number": "1",
							"header": "<div class=\"field-image\">  <img style=\"max-width: 100%;\" src=\"http://103.92.29.71:8081/images/BT/2/2.2.1.jpg\" alt=\"\"> </div> ",
							"value": {
								"A": "<div><i class=\"fa fa-check\"></i></div>",
								"B": "<div><i class=\"fa fa-times\"></i></div>"
							}
						}
					],
					"category": "NGHE",
					"listenContent": "医生说要住一个月，现在不能出院。"
				}, ...
			],
			"submitDate": "2021-05-15 10:36:29.0",
			"isPromote": false,
			"time": 5
		}
	],
	"totalResults": [
		{
			"hsk": 2,
			"totalScore": 0,
			"totalListenScore": 0,
			"totalReadingScore": 0,
			"wordAmount": 0
		}
	],
	"ranks": [
		{
			"userId": 71,
			"totalScore": 0,
			"titleId": 0,
			"userFullName": "Thị Thùy Trang Ngô",
			"wordAmount": 0,
			"hsk": 5
		}
	],
	"friendIds": [
		35
	],
	"userCurrentRank": 0,
	"rankingLevel": {
		"1": [
			{
				"userId": 176,
				"validChain": 0,
				"level": 1,
				"name": "Dam Hai Linh"
			}
		],
		"2": [
			
			{
				"userId": 119,
				"validChain": 1,
				"level": 2,
				"name": "Phạm Quốc Vương"
			}
		],
		"3": [
			{
				"userId": 3,
				"validChain": 2,
				"level": 3,
				"name": "Diệp Đức Phát"
			}
		]
	}
}
```

### getFriendsRequest
 - POST /user/v2/get-friends-request

### acceptFriendRequest
 - POST /user/v2/accept-friend-request/{friendKey}

### sendFriendRequest
 - POST /user/v2/send-friend-request/{friendId}

### sendFriendRequestWithKey
 - POST /user/v2/send-friend-request-by-key/{friendKey}

### getNote
 - GET /user/v2/get-note

