## Specification API for customer
- [1. Register](#1-register)
- [2. Login](#2-login)
- [3. Get me](#3-get-me)
- [4. Refresh token](#4-refresh-token)
- [5. Logout](#5-logout)
- [6. Confirm email](#6-confirm-email)
- [7. Forgot password](#7-forgot-password)
- [8. Reset password](#8-reset-password)
- [9. Oauth login](#9-oauth-login)
- [10. Change password](#10-change-password)
- [11. Get user's profile](#11-get-profile)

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
    "data": {
        "register": true
    }
}
```

Response message:
| Message | Description |
| ------------------------------------------------ | ---------------------------------------------- |
| Registered successfully, please check verification link in your email | Register successfully, sent verification link to registered email |
| Validation failed | Validate request body with constraints and throw errors if any |
| Password do not match confirm password | Password and confirm password don't match |
| User with this email already exists, please confirm your email | User with this email already exists and account is not activated |
| User is already activate login | User with this email already exists and account is activated |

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
    "data": {
        "login": {
            "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InZpbmhwaHVjY3NlQGdtYWlsLmNvbSIsImlkIjoiNDFiMGNhMDYtNGQzOS00ZjFlLWEzYTMtNjgwMzczNWYyMDIzIiwicm9sZSI6IkNVU1RPTUVSIiwiZGlzcGxheU5hbWUiOiJWxKluaCBQaMO6YyBUcuG6p24iLCJhdmF0YXIiOiJodHRwczovL3Jlcy5jbG91ZGluYXJ5LmNvbS9kbmV4Y2hmeHIvaW1hZ2UvdXBsb2FkL3YxNzEzODQwNzg2L3NhbXBsZXMvc21pbGUuanBnIiwiYWRkcmVzcyI6IjQ1IFTDom4gTOG6rXAsIETEqSBBbiwgQsOsbmggRMawxqFuZyIsInBob25lIjoiMDM5NjM1MDM2OSIsImdlbmRlciI6Ik1BTEUiLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4MjAyMiwiZXhwIjoxNzE3NDY4NDIyfQ.CQ1c_MumqSi9YySfOTrb2TCGPIz7HegBjRPN7yUTSLo",
            "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InZpbmhwaHVjY3NlQGdtYWlsLmNvbSIsImlkIjoiNDFiMGNhMDYtNGQzOS00ZjFlLWEzYTMtNjgwMzczNWYyMDIzIiwicm9sZSI6IkNVU1RPTUVSIiwiZGlzcGxheU5hbWUiOiJWxKluaCBQaMO6YyBUcuG6p24iLCJhdmF0YXIiOiJodHRwczovL3Jlcy5jbG91ZGluYXJ5LmNvbS9kbmV4Y2hmeHIvaW1hZ2UvdXBsb2FkL3YxNzEzODQwNzg2L3NhbXBsZXMvc21pbGUuanBnIiwiYWRkcmVzcyI6IjQ1IFTDom4gTOG6rXAsIETEqSBBbiwgQsOsbmggRMawxqFuZyIsInBob25lIjoiMDM5NjM1MDM2OSIsImdlbmRlciI6Ik1BTEUiLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4MjAyMiwiZXhwIjoxNzE4MjQ2MDIyfQ.wx4G2CMZjd0N3ZCixaBqWz5DPYKs-N2FX4jZCC4hrpM",
            "user": {
                "id": "41b0ca06-4d39-4f1e-a3a3-6803735f2023",
                "email": "vinhphuccse@gmail.com",
                "displayName": "Vĩnh Phúc Trần",
                "avatar": "https://res.cloudinary.com/dnexchfxr/image/upload/v1713840786/samples/smile.jpg",
                "role": "CUSTOMER",
                "status": 1
            }
        }
    }
}
```

Response messages:

| Message                                                  | Description                                                          |
| -------------------------------------------------------- | -------------------------------------------------------------------- |
| User logged in successfully                              | Login successfully, return access token, refresh token and user info |
| Validation failed                                        | Validate request body with constraints and throw errors if any   |
| Your account is not activated, please confirm your email | User with this email already exists and account is not activated     |
| Invalid credentials                                      | Invalid email or password                                            |

### 3. Get me

```
GET http://localhost:8080/graphql
```

Description: Get user info

Headers : 
```
Authorization: Bearer token
```
Request body: 
```
{
  "query": "query { getMe { id avatar role gender address displayName email phone } }"
}
```
Request body constraints: None

Optional query parameters: None

Response body:

```
{
    "data": {
        "getMe": {
            "id": "41b0ca06-4d39-4f1e-a3a3-6803735f2023",
            "avatar": "https://res.cloudinary.com/dnexchfxr/image/upload/v1713840786/samples/smile.jpg",
            "role": "CUSTOMER",
            "gender": "MALE",
            "address": "45 Tân Lập, Dĩ An, Bình Dương",
            "displayName": "Vĩnh Phúc Trần",
            "email": "vinhphuccse@gmail.com",
            "phone": "0396350369"
        }
    }
}
```

Response messages:

| Message                     | Description                |
| --------------------------- | -------------------------- |
| User retrieved successfully | Get user info successfully |
| Unauthorized                | Access token is expired    |
| Unauthorized                | Invalid token is sent      |
| Unauthorized                | No token is sent           |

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
    "data": {
        "refreshTokens": {
            "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InZpbmhwaHVjY3NlQGdtYWlsLmNvbSIsImlkIjoiNDFiMGNhMDYtNGQzOS00ZjFlLWEzYTMtNjgwMzczNWYyMDIzIiwicm9sZSI6IkNVU1RPTUVSIiwiZGlzcGxheU5hbWUiOiJWxKluaCBQaMO6YyBUcuG6p24iLCJhdmF0YXIiOiJodHRwczovL3Jlcy5jbG91ZGluYXJ5LmNvbS9kbmV4Y2hmeHIvaW1hZ2UvdXBsb2FkL3YxNzEzODQwNzg2L3NhbXBsZXMvc21pbGUuanBnIiwiYWRkcmVzcyI6IjQ1IFTDom4gTOG6rXAsIETEqSBBbiwgQsOsbmggRMawxqFuZyIsInBob25lIjoiMDM5NjM1MDM2OSIsImdlbmRlciI6Ik1BTEUiLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4MjQ4NSwiZXhwIjoxNzE3NDY4ODg1fQ.t5RIdiX1AbtkjCEoeGeCXuLbNxDCYLtMnbJ_kjBcu8U",
            "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InZpbmhwaHVjY3NlQGdtYWlsLmNvbSIsImlkIjoiNDFiMGNhMDYtNGQzOS00ZjFlLWEzYTMtNjgwMzczNWYyMDIzIiwicm9sZSI6IkNVU1RPTUVSIiwiZGlzcGxheU5hbWUiOiJWxKluaCBQaMO6YyBUcuG6p24iLCJhdmF0YXIiOiJodHRwczovL3Jlcy5jbG91ZGluYXJ5LmNvbS9kbmV4Y2hmeHIvaW1hZ2UvdXBsb2FkL3YxNzEzODQwNzg2L3NhbXBsZXMvc21pbGUuanBnIiwiYWRkcmVzcyI6IjQ1IFTDom4gTOG6rXAsIETEqSBBbiwgQsOsbmggRMawxqFuZyIsInBob25lIjoiMDM5NjM1MDM2OSIsImdlbmRlciI6Ik1BTEUiLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4MjQ4NSwiZXhwIjoxNzE4MjQ2NDg1fQ.OU9SL0G_Hz-tW9PeWqrcwgqRRGyo_N54pUubt7k_YtI"
        }
    }
}
```

Response messages:

| Message                       | Description                                                        |
| ----------------------------- | ------------------------------------------------------------------ |
| Tokens refreshed successfully | Refresh token successfully                                         |
| Validation failed             | Validate request body with constraints and throw errors if any |
| Invalid token                 | Refresh token is invalid                                           |

### 5. Logout

```
POST http://localhost:8080/graphql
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
    "data": {
        "logout": {
            "accessToken": "",
            "refreshToken": ""
        }
    }
}
```

Response messages:

| Message                      | Description             |
| ---------------------------- | ----------------------- |
| User logged out successfully | Logout successfully     |
| Token is expired             | Access token is expired |
| Unauthorized                 | No token is sent        |

### 6. Confirm email

```
POST http://localhost:8080/graphql
```
Description: Confirm email with verification token

Request body :

```
{
  "query": "mutation($tokenInput: TokenDto!) { confirmEmail(tokenInput: $tokenInput) { accessToken refreshToken user { id email displayName avatar role status } } }",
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
    "data": {
        "confirmEmail": {
            "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InBodWMudHJhbnZpbmgxM0BoY211dC5lZHUudm4iLCJpZCI6IjllZjQ3MWY2LWVkNGEtNGZkNi1iZTJlLTM5YTdjN2Y2MjA5MSIsInJvbGUiOiJDVVNUT01FUiIsImRpc3BsYXlOYW1lIjoiUGjDumMgVHLhuqduIiwiYXZhdGFyIjpudWxsLCJhZGRyZXNzIjpudWxsLCJwaG9uZSI6bnVsbCwiZ2VuZGVyIjpudWxsLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4MjgwMywiZXhwIjoxNzE3NDY5MjAzfQ.U1N_VWGEQUuQhcNH75tmA6go6ibwEnYbO1cWnguDJaA",
            "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InBodWMudHJhbnZpbmgxM0BoY211dC5lZHUudm4iLCJpZCI6IjllZjQ3MWY2LWVkNGEtNGZkNi1iZTJlLTM5YTdjN2Y2MjA5MSIsInJvbGUiOiJDVVNUT01FUiIsImRpc3BsYXlOYW1lIjoiUGjDumMgVHLhuqduIiwiYXZhdGFyIjpudWxsLCJhZGRyZXNzIjpudWxsLCJwaG9uZSI6bnVsbCwiZ2VuZGVyIjpudWxsLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4MjgwMywiZXhwIjoxNzE4MjQ2ODAzfQ.a51Pt4KkyUFFwDQOB6rNNK4On92CPPb3YMADRHXT1G4",
            "user": {
                "id": "9ef471f6-ed4a-4fd6-be2e-39a7c7f62091",
                "email": "phuc.tranvinh13@hcmut.edu.vn",
                "displayName": "Phúc Trần",
                "avatar": null,
                "role": "CUSTOMER",
                "status": 1
            }
        }
    }
}
```

Response messages:

| Message           | Description                                                        |
| ----------------- | ------------------------------------------------------------------ |
| Verify account    | Verify account successfully                                        |
| Validation failed | Validate request body with constraints and throw errors if any |
| Invalid token     | Token is invalid                                                   |
| Token expired     | Token is expired                                                   |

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
    "data": {
        "forgotPassword": "Reset password link sent successfully"
    }
}
```

Response messages:

| Message                                               | Description                                                        |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| Reset password link sent                              | Reset password link sent successfully                              |
| Validation failed                                     | Validate request body with constraints and throw errors if any |
| User with this email does not exist                   | User with this email not found                                     |
| Your account is not active, please confirm your email | User with this email already exists and account is not activated   |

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
    "data": {
        "resetPassword": {
            "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InBodWMudHJhbnZpbmgxM0BoY211dC5lZHUudm4iLCJpZCI6IjllZjQ3MWY2LWVkNGEtNGZkNi1iZTJlLTM5YTdjN2Y2MjA5MSIsInJvbGUiOiJDVVNUT01FUiIsImRpc3BsYXlOYW1lIjoiUGjDumMgVHLhuqduIiwiYXZhdGFyIjpudWxsLCJhZGRyZXNzIjpudWxsLCJwaG9uZSI6bnVsbCwiZ2VuZGVyIjpudWxsLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4Mjk1NywiZXhwIjoxNzE3NDY5MzU3fQ.nAI52kivl1jI46MlD9YpLUSZ9KaVB6RanBek2yp9K54",
            "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InBodWMudHJhbnZpbmgxM0BoY211dC5lZHUudm4iLCJpZCI6IjllZjQ3MWY2LWVkNGEtNGZkNi1iZTJlLTM5YTdjN2Y2MjA5MSIsInJvbGUiOiJDVVNUT01FUiIsImRpc3BsYXlOYW1lIjoiUGjDumMgVHLhuqduIiwiYXZhdGFyIjpudWxsLCJhZGRyZXNzIjpudWxsLCJwaG9uZSI6bnVsbCwiZ2VuZGVyIjpudWxsLCJzdGF0dXMiOjEsImlhdCI6MTcxNzM4Mjk1NywiZXhwIjoxNzE4MjQ2OTU3fQ.wWv38FecGZhsuernZQbh74fQzk5e0jvQN3_3dZlHddw",
            "user": {
                "id": "9ef471f6-ed4a-4fd6-be2e-39a7c7f62091",
                "email": "phuc.tranvinh13@hcmut.edu.vn",
                "displayName": "Phúc Trần",
                "avatar": null,
                "role": "CUSTOMER",
                "gender": null,
                "status": 1,
                "address": null,
                "phone": null
            }
        }
    }
}
```

Response messages:

| Message                                | Description                                                        |
| -------------------------------------- | ------------------------------------------------------------------ |
| Password reset successfully            | Password reset successfully                                        |
| Validation failed                      | Validate request body with constraints and throw errors if any |
| Invalid token                          | Token is invalid                                                   |
| Password do not match confirm password | Password and confirm password don't match                          |
| Token expired     | Token is expired                                                   |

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
    "data": {
        "oauth": {
            "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjAwNmY1YmFlLWZkN2ItNDA1Ny1hOTliLWU0ZGUyYTEzOGQyZiIsImVtYWlsIjoidmluaHBodWNjbGFAZ21haWwuY29tIiwicm9sZSI6IkNVU1RPTUVSIiwiZGlzcGxheU5hbWUiOiJWxKluaCBQaMO6YyBUcuG6p24iLCJhdmF0YXIiOiJodHRwczovL2xoMy5nb29nbGV1c2VyY29udGVudC5jb20vYS9BQ2c4b2NLc2ZYMXV2V2lZcC1FdGFScjVBanJ4WU9ZS3Q3dEVSWnVEOHZxSjQ0VzhNUFN1b1E9czk2LWMiLCJhZGRyZXNzIjoiNDUgVMOibiBM4bqtcCwgRMSpIEFuLCBCw6xuaCBExrDGoW5nIiwicGhvbmUiOiIwMzk2MzUwMzY5IiwiZ2VuZGVyIjoiTUFMRSIsInN0YXR1cyI6MSwiaWF0IjoxNzE3MzgzMDA1LCJleHAiOjE3MTc0Njk0MDV9.0ZleAJ8mJA6nrxXJ0P1Iq85LeHVyoa6TKVW86kIFCQM",
            "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjAwNmY1YmFlLWZkN2ItNDA1Ny1hOTliLWU0ZGUyYTEzOGQyZiIsImVtYWlsIjoidmluaHBodWNjbGFAZ21haWwuY29tIiwicm9sZSI6IkNVU1RPTUVSIiwiZGlzcGxheU5hbWUiOiJWxKluaCBQaMO6YyBUcuG6p24iLCJhdmF0YXIiOiJodHRwczovL2xoMy5nb29nbGV1c2VyY29udGVudC5jb20vYS9BQ2c4b2NLc2ZYMXV2V2lZcC1FdGFScjVBanJ4WU9ZS3Q3dEVSWnVEOHZxSjQ0VzhNUFN1b1E9czk2LWMiLCJhZGRyZXNzIjoiNDUgVMOibiBM4bqtcCwgRMSpIEFuLCBCw6xuaCBExrDGoW5nIiwicGhvbmUiOiIwMzk2MzUwMzY5IiwiZ2VuZGVyIjoiTUFMRSIsInN0YXR1cyI6MSwiaWF0IjoxNzE3MzgzMDA1LCJleHAiOjE3MTgyNDcwMDV9.gZWyAzMFBDUcQfmZYJMDgNCfOLxQ_l-DOZTXpdS1qgA",
            "user": {
                "id": "006f5bae-fd7b-4057-a99b-e4de2a138d2f",
                "displayName": "Vĩnh Phúc Trần",
                "address": "45 Tân Lập, Dĩ An, Bình Dương",
                "avatar": "https://lh3.googleusercontent.com/a/ACg8ocKsfX1uvWiYp-EtaRr5AjrxYOYKt7tERZuD8vqJ44W8MPSuoQ=s96-c",
                "gender": "MALE"
            }
        }
    }
}
```

Response messages:

| Message                     | Description                |
| --------------------------- | -------------------------- |
| User logged in successfully | Login successfully         |
| Validation failed           | Validate request body with constraints and throw errors if any |

### 10. Change password

```
POST http://localhost:8080/graphql
```

Description: Change user's password

Request body:

```
{
  "query": "mutation ($changePasswordInput: ChangePasswordDto!) { changePassword(changePasswordInput: $changePasswordInput) }",
  "variables": {
    "changePasswordInput": {
      "oldPassword": "12345678",
      "newPassword": "123456789",
      "confirmPassword": "123456789"
    }
  }
}

```

Request body constraints:

| Field           | Type   | Constraints                              |
| --------------- | ------ | ---------------------------------------- |
| email           | string | Must be email format                     |

Optional query parameters: None

Response body :
```
{
    "data": {
        "changePassword": true
    }
}
```

Response messages:

| Message                     | Description                |
| --------------------------- | -------------------------- |
| User change password successfully | Change password successfully         |
| Validation failed           | Validate request body with constraints and throw errors if any |

### 11. Get user profile

```
GET {{baseURL}}/api/user/profile
```

Description: Get user's information

Request body: None

Request body constraints: None

Optional query parameters: None

Response body:

```
{
    "statusCode": 200,
    "message": "Profile retrieved successfully",
    "data": {
        "id": "41b0ca06-4d39-4f1e-a3a3-6803735f2023",
        "email": "vinhphuccse@gmail.com",
        "displayName": "Vĩnh Phúc Trần",
        "avatar": "https://res.cloudinary.com/dnexchfxr/image/upload/v1713840786/samples/smile.jpg",
        "address": "45 Tân Lập, Dĩ An, Bình Dương",
        "phone": "0396350369",
        "gender": "MALE",
        "role": "CUSTOMER",
        "status": 1,
        "loginFrom": ""
    }
}
```

Response codes:
| Status Code | Message | Description |
| ------------- | ------------------------------------------------ | ---------------------------------------------- |
| 200 | Profile retrieved successfully | Get user's information successfully |
400 | Validation failed | Validate request body with constraints and throw errors if any |

