原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/get-token/isvapp-app-access-token

# Access application of third-partyaccess\_token

Get authorization for third-party application `access_token`The `access_token` Only represents the user itself, without any tenant attributes.

## Request description

| **Request URL** | **<https://openapi.wps.cn/oauth2/token>** |
| --- | --- |
| **Request method** | POST |
| **Permission requirements** | None |

## Request header

| **Header Name** | **Parameter type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/x-www-form-urlencoded` |

## Request body (Body)

| **Name** | **Parameter type** | **Required** | **Description** |
| --- | --- | --- | --- |
| grant\_type | string | Yes | Authorization type, use:`client_credentials` |
| client\_id | string | Yes | Apply APPID |
| client\_secret | string | Yes | Apply APPKEY |

## Request URL example

```
[POST] https://openapi.wps.cn/oauth2/token

```

## Request body example

```
// Content-Type: application/x-www-form-urlencoded
// 数据示例

grant_type=client_credentials&client_id=AK2024*********&client_secret=6*********

```

## Interface successful response body

> 
> 📌 **Please note:**
> Each `access_token` valid duration is `2 hr`If `access_token` not expired, it can still be used until the expiry date `expires_in` Expires.
> In actual development docking, the application should maintain `access_token` valid state, and prioritize the already obtained when calling the interface `access_token`It is not necessary and not recommended to request again each time `access_token`.
> 
> 
> 

| **Name** | **Parameter type** | **Description** |
| --- | --- | --- |
| access\_token | string | Authorize tokenThe `access_token` Only represents the user itself, without any tenant attributes |
| expires\_in | integer | Valid duration, unit: seconds |
| token\_type | string | token Type, generally is bearer |

## Interface failed response body

| **Name** | **Parameter type** | **Description** |
| --- | --- | --- |
| code | integer | Error code. Non- 0 indicates failure, refer to[Status Code Description](https://open.wps.cn) |
| msg | string | Error Message |

## Response body example

```
// Content-Type: application/json

{
  "access\_token": "eyJhbGciOiJFUzI1N\*\*\*\*\*\*\*\*\*\*HQ\_JoHbcrL4mZK9Xxg",
  "expires\_in": 7200,
  "token\_type": "bearer"
}

```
