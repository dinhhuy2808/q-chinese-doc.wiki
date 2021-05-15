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
``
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

