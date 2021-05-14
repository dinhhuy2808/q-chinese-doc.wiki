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

### updateAvatar
 - POST /user/v2/update/avatar

### changePassword
 - POST /user/v2/changePassword

### findUser
 - POST /user/v2/find-user/{phone}

### addGroup
 - POST /user/v2/add-group/{friendId}/{roomKey}

### getUserkey
 - GET /user/v2/getUserkey

### user
 - GET /user/check/{phone}

### getFriends
 - POST /user/v2/get-friends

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

