前台

`{domain}/api`

**目錄**

[TOC]

## 使用者

### 登入

```
POST /login
```

**Request**

參數名稱說明

| 欄位     | 名稱     | 型別   |
| -------- | -------- | ------ |
| email    | 電子郵件 | string |
| password | 密碼     | string |

參數範例

```json
[{
    "data": {
        "email": "oxbridge@oxbridge.com",
        "password": "123456789"
    }
}]
```

**Response**

成功

```json
[{
    "status": "success",
    "data": {
        "id": 2,
        "email": "backstage@oxbridge.com",
        "type": "BECKSTAGE"
    }
}]
```

失敗

```json
[{
    "status": "error",
    "error": {
        "type": "AUTH_ERROR",
        "message": "ROLE_ERROR",
        "code": "A00003"
    }
}]
```

---

### 註冊

```
POST /users
```

### 寄出重設密碼信件

```
POST /password/send-reset-email
```

**Request**

參數範例

```json
[{
    "data" : {
        "email":"backstage@oxbridge.com"
    }
}]
```

**Response**

成功

```json
[{
    "status": "success",
    "data": {}
}]
```
### 重設密碼

```
POST /password/reset
```

**Request**

參數名稱說明

| 欄位     | 名稱     | 型別   |
| -------- | -------- | ------ |
| email    | 電子郵件 | string |

參數範例

```json
[{
    "data": {
        "email": "oxbridge@oxbridge.com"
        "password":"88888888",
        "password_confirmation":"88888888",
        "token":"85143bdbe1bce589f8e2ff1b52066dc9c042571ee053c8885e8ce5db122bf5cd"
    }
}]
```

**Response**

成功

```json
[{
    "status": "success",
    "data": "passwords.reset"
}]
```

---

###  取得使用者資訊

```
GET /user-info
```

**Request**

參數名稱說明

無

**Response**

成功

```json
[
    {
        "status": "success",
        "data": {
            "user": {
                "id": 1,
                "email": "oxbridge@oxbridge.com",
                "status": "ENABLE",
                "name": "AgentUser",
                "role": "COUNSELOR"
            },
            "agency": {
                "id": 1,
                "name": "Misty",
                "status": "ACTIVE",
                "marketer": {
                    "id": 84,
                    "name": "Keira Casper",
                    "email": "backstage62@oxbridge.com"
                },
                "accountOfficer": {
                    "id": 45,
                    "name": "Alf Graham",
                    "email": "backstage23@oxbridge.com"
                },
                "applicationOfficer": {
                    "id": 47,
                    "name": "Iva Treutel",
                    "email": "backstage25@oxbridge.com"
                },
                "readTrialTermsAt": "2020-11-10 04:07:30",
                "trialStartedAt": 1583886440,
                "trialEndedAt": 1586392040
            }
        }
    }
]
```
