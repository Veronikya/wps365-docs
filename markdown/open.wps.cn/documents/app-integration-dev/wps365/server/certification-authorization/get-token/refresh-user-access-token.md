原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/get-token/refresh-user-access-token

# Refresh User access\_token

## Request Description

| **Request Address** | **<https://openapi.wps.cn/oauth2/token>** |
| --- | --- |
| **Request Method** | POST |
| **Permission Required** | None |

## Request Header

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/x-www-form-urlencoded` |

## Request BodyBody)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| grant\_type | string | Yes | License Type, Use:`refresh_token` |
| refresh\_token | string | Yes | refresh\_token The value |
| client\_id | string | Yes | Apply APPID |
| client\_secret | string | Yes | Apply APPKEY |

## Request Address Example

```
[POST] https://openapi.wps.cn/oauth2/token

```

## Request Body Example

```
// Content-Type: application/x-www-form-urlencoded
// 数据示例

grant_type=refresh_token&refresh_token=eyJh**********&client_id=AK2024*********&client_secret=6*********

```

## Successful API response body

> 
> 📌 **Please note:**
> Each `access_token` The validity period is `2 hr`, if `access_token` Not expired and usable until the expiration date `expires_in` Expired.
> During actual development integration, the application should maintain `access_token` Valid State, use the acquired one when calling the interface. `access_token`Unnecessary and not recommended to request every time. `access_token`.
> 
> 
> 

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| access\_token | string | Authorize token |
| expires\_in | integer | Authorize token Valid Duration, Unit: Seconds |
| refresh\_token | string | User Refresh token |
| refresh\_expires\_in | string | User Refresh token Valid Duration, Unit: Seconds |
| token\_type | string | token Type, generally as bearer |

## Interface Failure Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Error Code: Not 0 Indicate Failure, Reference["Status Code Explanation"](https://open.wps.cn) |
| msg | string | Error Message |

## Response Body Example

```
// Content-Type: application/json

{
  "access\_token": "eyJhbGciOiJFUzI1N\*\*\*\*\*\*\*\*\*\*HQ\_JoHbcrL4mZK9Xxg",
  "expires\_in": 7200,
  "refresh\_token": "eyJhbGciOiJFUzI1N\*\*\*\*\*\*\*\*\*\*HQ\_JoHbcrL4mZK9Xxg",
  "refresh\_expires\_in": 2592000,
  "token\_type": "bearer"
}

```
