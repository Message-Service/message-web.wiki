### 1. 회원가입 (User Signup)

**URI:** `/users/signup`

**Method:** `POST`

#### **Request Body**

```json
{
  "email": "string",
  "password": "string",
  "username": "string"
}
```

#### **Response Codes**

- `201 Created` - 회원가입 성공
- `400 Bad Request` - 유효하지 않은 입력
- `409 Conflict` - 중복된 이메일

---

### 2. 로그인 (User Signin)

**URI:** `/users/signin`

**Method:** `POST`

#### **Request Body**

```json
{
  "email": "string",
  "password": "string"
}
```

#### **Response Codes**

- `201 Created` - 로그인 성공
- `400 Bad Request` - 유효하지 않은 입력
- `404 Not Found` - 사용자 없음

#### **Response Body**

```json
{
  "accessToken": "string"
}
```

---

### 3. 로그아웃 (User Signout)

**URI:** `/users/signout`

**Method:** `POST`

#### **Request Body**

```json
{
  "userId": "integer"
}
```

#### **Response Codes**

- `200 OK` - 로그아웃 성공
- `400 Bad Request` - 유효하지 않은 입력

---

### 4. 탈퇴 (User Deletion)

**URI:** `/users` 

**Method:** `DELETE`

#### **Request Body**

```json
{
  "userId": "integer"
}
```

#### **Response Codes**

- `204 No Content` - 탈퇴 성공
- `400 Bad Request` - 유효하지 않은 입력

---

### 5. 채팅방 생성 (Create Chat Room)

**URI:** `/users/{userId}/room` 

**Method:** `POST`

#### **Path Parameter**

- `userId` (integer) - 사용자 ID

#### **Request Body**

```json
{
  "roomName": "string"
}
```

#### **Response Codes**

- `201 Created` - 채팅방 생성 성공
- `400 Bad Request` - 유효하지 않은 입력
- `409 Conflict` - 중복된 채팅방 이름

#### **Response Body**

```json
{
  "room": {
    "roomId": "integer",
    "roomName": "string"
  }
}
```

---

### 6. 채팅방 검색 (Search Chat Rooms)

**URI:** `/users/{userId}/rooms` **Method:** `GET`

#### **Path Parameter**

- `userId` (integer) - 사용자 ID

#### **Query Parameter**

- `searchValue` (string) - 검색어

#### **Response Codes**

- `200 OK` - 검색 성공
- `400 Bad Request` - 유효하지 않은 입력
- `404 Not Found` - 검색 결과 없음

#### **Response Body**

```json
{
  "rooms": [
    {
      "roomId": "integer",
      "roomName": "string"
    }
  ]
}
```

---

### 7. 채팅방 입장 (Join Chat Room)

**URI:** `/rooms/{roomId}/member` 

**Method:** `POST`

#### **Path Parameter**

- `roomId` (integer) - 채팅방 ID

#### **Response Codes**

- `201 Created` - 입장 성공
- `400 Bad Request` - 유효하지 않은 입력
- `409 Conflict` - 이미 입장한 방

#### **Response Body**

```json
{
  "member": {
    "memberId": "integer",
    "userId": "integer",
    "roomId": "integer",
    "memberName": "string"
  }
}
```

---

### 8. 채팅방 내 멤버 조회 (Get Chat Room Members)

**URI:** `/rooms/{roomId}/members` 

**Method:** `GET`

#### **Path Parameter**

- `roomId` (integer) - 채팅방 ID

#### **Response Codes**

- `200 OK` - 조회 성공
- `400 Bad Request` - 유효하지 않은 입력
- `404 Not Found` - 멤버 없음

#### **Response Body**

```json
{
  "members": [
    {
      "memberId": "integer",
      "userId": "integer",
      "roomId": "integer",
      "memberName": "string"
    }
  ]
}
```

---

### 9. 채팅방 메시지 조회 (Get Chat Messages)

**URI:** `/rooms/{roomId}/messages` 

**Method:** `GET`

#### **Query Parameters**

- `roomId` (integer) - 채팅방 ID
- `startMessageId` (integer) - 메시지 조회 시작 ID

#### **Response Codes**

- `200 OK` - 조회 성공
- `400 Bad Request` - 유효하지 않은 입력
- `404 Not Found` - 메시지 없음

#### **Response Body**

```json
{
  "messages": [
    {
      "messageId": "integer",
      "roomId": "integer",
      "messageContent": "string"
    }
  ]
}
```

---

### **Resource Definitions**

#### **Room Object**

```json
{
  "roomId": "integer",
  "roomName": "string"
}
```

#### **Member Object**

```json
{
  "memberId": "integer",
  "userId": "integer",
  "roomId": "integer",
  "memberName": "string"
}
```

#### **Message Object**

```json
{
  "messageId": "integer",
  "roomId": "integer",
  "messageContent": "string"
}
```
