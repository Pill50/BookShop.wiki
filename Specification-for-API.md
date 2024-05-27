## Specification API for customer
- [1. Register](#1-register)
- [2. Login](#2-login)
- [3. Get me](#3-get-me)
- [4. Refresh token](#4-refresh-token)
- [5. Logout](#5-logout)
- [6. Confirm email](#6-confirm-email)
- [7. Forgot password](#8-forgot-password)
- [8. Reset password](#9-reset-password)
- [9. Oauth login](#10-oauth-login)

### 1. Register

```
POST http://localhost:8080/graphql
```

Description: Register a new user with email, username, and password and send verification link to email registered.

Request body:

```
{
  "query": "mutation($registerInput: RegisterDto!) { register(registerInput: $registerInput) }",
  "variables": {
    "registerInput": {
      "email": "vinhphuccse@gmail.com",
      "password": "12345678",
      "confirmPassword": "12345678",
      "displayName": "Phúc Trần"
    }
  }
}
```

Request body constraints:

| Field           | Type   | Constraints                              |
| --------------- | ------ | ---------------------------------------- |
| email           | string | Must be email format                     |
| password        | string | Must be between 8 and 20 characters long |
| confirmPassword | string | Must be between 8 and 20 characters long |
| displayName     | string | Must be between 3 and 20 characters long |

Optional query parameters: None

Response body:

```
{
    "statusCode": 201,
    "message": "Registered successfully, please check verification link in your email",
    "data": null
}
```

Response codes:
| Status Code | Message | Description |
| ------------- | ------------------------------------------------ | ---------------------------------------------- |
| 201 | Registered successfully, please check verification link in your email | Register successfully, sent verification link to registered email |
400 | Validation failed | Validate request body with constraints and throw errors if any |
400 | Password do not match confirm password | Password and confirm password don't match |
400 | User with this email already exists, please confirm your email | User with this email already exists and account is not activated |
400 | User with this email already exists, please login | User with this email already exists and account is activated |

### 2. Login

```
POST http://localhost:8080/graphql
```

Description: Login with email and password

Request body:

```
{
  "query": "mutation($loginInput: LoginDto!) { login(loginInput: $loginInput) { accessToken refreshToken user { id email displayName avatar role status } } }",
  "variables": {
    "loginInput": {
      "email": "vinhphuccse@gmail.com",
      "password": "123456789"
    }
  }
}

```

Request body constraints:

| Field    | Type   | Constraints                              |
| -------- | ------ | ---------------------------------------- |
| email    | string | Must be email format                     |
| password | string | Must be between 8 and 20 characters long |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "User logged in successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE1MjYsImV4cCI6MTY4ODY1MTUzNn0.CfsH4jyZ84qr39YJoBjAYvjOqOyNxqQUPEn7weQrW80",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE1MjYsImV4cCI6MTY4ODczNzkyNn0.OFZu2r3WQqaH8CTAaR9SZJxpg2yGHz7vzOSyfresoo0",
        "user": {
            "id": "cljqvk08e0000sbl0ihp8i83l",
            "email": "ngogiaphong321@gmail.com",
            "displayName": "Tran Vinh Phuc",
            "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message                                                  | Description                                                          |
| ----------- | -------------------------------------------------------- | -------------------------------------------------------------------- |
| 200         | User logged in successfully                              | Login successfully, return access token, refresh token and user info |
| 400         | Validation failed                                        | Validate request body with constraints and throw errors if any   |
| 400         | Your account is not activated, please confirm your email | User with this email already exists and account is not activated     |
| 400         | Invalid credentials                                      | Invalid email or password                                            |

### 3. Get me

```
GET http://localhost:8080/graphql
```

Description: Get user info

Headers : 
```
Authorization: Bearer token
```

Request body: None

Request body constraints: None

Optional query parameters: None

Response body:

```
{
    "statusCode": 200,
    "message": "User retrieved successfully",
    "data": {
        "email": "ngogiaphong321@gmail.com",
        "id": "cljqvk08e0000sbl0ihp8i83l",
        "role": "user",
        "displayName": "Tran Vinh Phuc",
        "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
        "status": 1,
        "iat": 1688651526,
        "exp": 1688651536
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | User retrieved successfully | Get user info successfully |
| 401         | Unauthorized                | Access token is expired    |
| 401         | Unauthorized                | Invalid token is sent           |
| 401         | Unauthorized                | No token is sent           |

### 4. Refresh token

```
POST http://localhost:8080/graphql
```

Description: Refresh access token with refresh token

Request body :

```
{
  "query": "mutation ($refreshTokensInput: RefreshTokensDto!) { refreshTokens(refreshTokensInput: $refreshTokensInput) { accessToken refreshToken } }",
  "variables": {
    "refreshTokensInput": {
      "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InZpbmhwaHVjY3NlQGdtYWlsLmNvbSIsImlkIjoiOGFkOWU1ZTctZmNmMy00Y2RkLWJmMGQtMThkOGEyZjA2YThmIiwicm9sZSI6IkNVU1RPTUVSIiwiZGlzcGxheU5hbWUiOiJQaMO6YyBUcuG6p24iLCJhdmF0YXIiOm51bGwsImFkZHJlc3MiOm51bGwsInBob25lIjpudWxsLCJnZW5kZXIiOm51bGwsInN0YXR1cyI6MSwiaWF0IjoxNzE1NzUzNDc5LCJleHAiOjE3MTY2MTc0Nzl9.q7Za3bb43tk46uj3JIZUQR2KbNi3k9dv15PZaJ60hsQ"
    }
  }
}

```

Request body constraints:

| Field        | Type   | Constraints       |
| ------------ | ------ | ----------------- |
| refreshToken | string | Must be not empty |

Optional query parameters: None

Response body :

```
{
    "statusCode": 201,
    "message": "Tokens refreshed successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE2MzEsImV4cCI6MTY4ODY1MTY0MX0.7_N_AWEAobeoLcu3uG2E2rXZR2la8_TkvmEvYAMBawc",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE2MzEsImV4cCI6MTY4ODczODAzMX0.sgWLjE7sUce5_0dakY7oWs0-SXFMjFv_FPdn8GdsPCM"
    }
}
```

Response codes:

| Status Code | Message                       | Description                                                        |
| ----------- | ----------------------------- | ------------------------------------------------------------------ |
| 201         | Tokens refreshed successfully | Refresh token successfully                                         |
| 400         | Validation failed             | Validate request body with constraints and throw errors if any |
| 400         | Invalid token                 | Refresh token is invalid                                           |

### 5. Logout

```
POST HTTP://localhost:8080/graphql
```

Description: User logout

Headers : 
```
Authorization: Bearer token
```
Request body: 

```
{
  "query": "mutation { logout { accessToken refreshToken } }"
}

```

Request body constraints: None

Optional query parameters: None

Response body:

```
{
    "statusCode": 200,
    "message": "User logged out successfully",
    "data": {
        "accessToken": "",
        "refreshToken": ""
    }
}
```

Response codes:

| Status Code | Message                      | Description             |
| ----------- | ---------------------------- | ----------------------- |
| 200         | User logged out successfully | Logout successfully     |
| 400         | Token is expired                 | Access token is expired |
| 401         | Unauthorized                 | No token is sent        |

### 6. Confirm email

```
POST /api/auth/confirm
```

Description: Confirm email with verification token

Request body :

```
{
  "query": "mutation($tokenInput: TokenInput!) { confirmEmail(tokenInput: $tokenInput) { accessToken refreshToken user { id email displayName avatar role status } } }",
  "variables": {
    "tokenInput": {
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjhhZDllNWU3LWZjZjMtNGNkZC1iZjBkLTE4ZDhhMmYwNmE4ZiIsImlhdCI6MTcxNTcwNzA2MCwiZXhwIjoxNzE1NzA3OTYwfQ.WzZsyhqxWiVQl0_Y6EFru0j5_FGqL9z4lW4IcDeFR_4"
    }
  }
}

```

Request body constraints:

| Field | Type   | Constraints       |
| ----- | ------ | ----------------- |
| token | string | Must be not empty |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "Verify account successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTIwMzMsImV4cCI6MTY4ODY1MjA0M30.fXesrkZc8wTTVG8K0jFNw9USICbib9MZZDxTYoyNYHc",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTIwMzMsImV4cCI6MTY4ODczODQzM30.GVJ6zjHboMBeicJUgvX86bbt43fmi15kkVKKsNv8bW8",
        "user": {
            "id": "cljr7a1u40000sbnuffakfpzs",
            "email": "ngogiaphong123@gmail.com",
            "displayName": "Ngo Gia Phong",
            "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message           | Description                                                        |
| ----------- | ----------------- | ------------------------------------------------------------------ |
| 200         | Verify account    | Verify account successfully                                        |
| 400         | Validation failed | Validate request body with constraints and throw errors if any |
| 400         | Invalid token     | Token is invalid                                                   |
| 400         | Token expired     | Token is expired                                                   |

### 7. Forgot password

```
POST http://localhost:8080/graphql
```

Description: Send reset password link to email registered

Request body :

```
{
  "query": "mutation ($forgotPasswordInput: ForgotPasswordDto!) { forgotPassword(forgotPasswordInput: $forgotPasswordInput) }",
  "variables": {
    "forgotPasswordInput": {
      "email": "vinhphuccse@gmail.com"
    }
  }
}

```

Request body constraints:

| Field | Type   | Constraints       |
| ----- | ------ | ----------------- |
| email | string | Must be not empty |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "Reset password link sent successfully",
    "data": null
}
```

Response codes:

| Status Code | Message                                               | Description                                                        |
| ----------- | ----------------------------------------------------- | ------------------------------------------------------------------ |
| 200         | Reset password link sent                              | Reset password link sent successfully                              |
| 400         | Validation failed                                     | Validate request body with constraints and throw errors if any |
| 400         | User with this email does not exist                   | User with this email not found                                     |
| 400         | Your account is not active, please confirm your email | User with this email already exists and account is not activated   |

### 8. Reset password

```
POST http://localhost:8080/graphql
```

Description: Reset password with reset password token

Request body :

```
{
  "query": "mutation($resetPasswordInput: ResetPasswordDto!) { resetPassword(resetPasswordInput: $resetPasswordInput) { accessToken refreshToken user { id email displayName avatar role gender status address phone } } }",
  "variables": {
    "resetPasswordInput": {
      "password": "123456789",
      "confirmPassword": "123456789",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjhhZDllNWU3LWZjZjMtNGNkZC1iZjBkLTE4ZDhhMmYwNmE4ZiIsImlhdCI6MTcxNTc1MzI2MywiZXhwIjoxNzE1NzU0MTYzfQ.qkBtd0HIV-4fxgOCp4Y_LU3oCQyIaV6dJp7ShRtfpuo"
    }
  }
}

```

Request body constraints:

| Field           | Type   | Constraints                              |
| --------------- | ------ | ---------------------------------------- |
| token           | string | Must be not empty                        |
| password        | string | Must be between 8 and 20 characters long |
| confirmPassword | string | Must be between 8 and 20 characters long |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "Password reset successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTI2OTAsImV4cCI6MTY4ODY1MjcwMH0.HzXAg2aMLQKuupwiS8hMkbBaNJtBHjqnqRywRbDkZZw",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTI2OTAsImV4cCI6MTY4ODczOTA5MH0.vQjJSS3DJh1s9w8Se7gALSDxe6RiLFl30KUBPerD0dM",
        "user": {
            "id": "cljr7a1u40000sbnuffakfpzs",
            "email": "ngogiaphong123@gmail.com",
            "displayName": "Ngo Gia Phong",
            "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message                                | Description                                                        |
| ----------- | -------------------------------------- | ------------------------------------------------------------------ |
| 200         | Password reset successfully            | Password reset successfully                                        |
| 400         | Validation failed                      | Validate request body with constraints and throw errors if any |
| 400         | Invalid token                          | Token is invalid                                                   |
| 400         | Password do not match confirm password | Password and confirm password don't match                          |
| 400         | Token expired     | Token is expired                                                   |

### 9. Oauth login

```
POST http://localhost:8080/graphql
```

Description: Login with Google, Facebook, Github account

Request body : 
```
{
  "query": "mutation($oauthInput: OAuthDto!) { oauth(oauthInput: $oauthInput) { accessToken refreshToken user { id displayName address avatar gender } } }",
  "variables": {
    "oauthInput": {
      "authId": "110387486358267669243",
      "email": "vinhphuccla@gmail.com",
      "displayName": "Vĩnh Phúc Trần",
      "avatar": "https://res.cloudinary.com/dnexchfxr/image/upload/v1714968646/Nestjs/kz0kgfcwaychlsumuren.png",
      "loginFrom": "google.com"
    }
  }
}

```

Request body constraints:

| Field        | Type   | Constraints       |
| ------------ | ------ | ----------------- |
| authId       | string | Must be not empty |
| email        | string | Must be not empty |
| displayName  | string | Must be not empty |
| avatar       | string | Must be not empty |
| loginFrom    | string | Must be not empty |

Optional query parameters: None

Response body :
```
{
    "statusCode": 200,
    "message": "User logged in successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImRvazIzMDhAZ21haWwuY29tIiwiaWQiOiJjbGp1c2k1OHkwMDAwazY5emt3Yndyazl5Iiwicm9sZSI6InVzZXIiLCJkaXNwbGF5TmFtZSI6IlBo4bqhbSBRdeG7kWMgQ8aw4budbmciLCJhdmF0YXIiOiJodHRwczovL2F2YXRhcnMuZ2l0aHVidXNlcmNvbnRlbnQuY29tL3UvNDQ5OTg3Njg_dj00Iiwic3RhdHVzIjoxLCJpYXQiOjE2ODg5MDU5MzQsImV4cCI6MTY4ODkwNTk0NH0.Aq6JtCxAvyRF3BVThdtpdA7CUbCjmY_3yuzJFVpTpHI",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImRvazIzMDhAZ21haWwuY29tIiwiaWQiOiJjbGp1c2k1OHkwMDAwazY5emt3Yndyazl5Iiwicm9sZSI6InVzZXIiLCJkaXNwbGF5TmFtZSI6IlBo4bqhbSBRdeG7kWMgQ8aw4budbmciLCJhdmF0YXIiOiJodHRwczovL2F2YXRhcnMuZ2l0aHVidXNlcmNvbnRlbnQuY29tL3UvNDQ5OTg3Njg_dj00Iiwic3RhdHVzIjoxLCJpYXQiOjE2ODg5MDU5MzQsImV4cCI6MTY4ODk5MjMzNH0.w0Gz9QEGz7VUxNtaGFCmnppN9TGpcGosRWxN0sgAfP8",
        "user": {
            "id": "cljusi58y0000k69zkwbwrk9y",
            "email": "dok2308@gmail.com",
            "displayName": "Phạm Quốc Cường",
            "avatar": "https://avatars.githubusercontent.com/u/44998768?v=4",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | User logged in successfully | Login successfully         |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |
