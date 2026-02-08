原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/get-token/selfapp-tenant-access-token

# Create Application to Acquire Tenantaccess\_token

## Request Description

| **Request URL** | **<https://openapi.wps.cn/oauth2/token>** |
| --- | --- |
| **Request Method** | POST |
| **Permission Requirements** | None |

## Request Header

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/x-www-form-urlencoded` |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| grant\_type | string | Yes | Authorization Type, Usage:`client_credentials` |
| client\_id | string | Yes | Apply APPID |
| client\_secret | string | Yes | Apply APPKEY |

## Request URL Example

```
[POST] https://openapi.wps.cn/oauth2/token

```

## Request Body Example

```
// Content-Type: application/x-www-form-urlencoded
// 数据示例

grant_type=client_credentials&client_id=AK2024*********&client_secret=6*********

```

## Successful Response Body

> 
> 📌 **Please Note:**
> Each `access_token` has a validity period of `2 hr`, if `access_token` is not expired, it can still be used until the validity period `expires_in` expires.
> in actual development interface, the application should maintain `access_token` 's valid status, and use the obtained `access_token`, it's unnecessary and not recommended to request a new one each time `access_token`.
> 
> 
> 

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| access\_token | string | Authorize token |
| expires\_in | integer | Validity Period, Unit: Seconds |
| token\_type | string | token Type, generally bearer |

## Failed Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Error Code. Non- 0 indicates failure, refer to['Status Code Description'](https://open.wps.cn) |
| msg | string | Error Message |

## Response Body Example

```
// Content-Type: application/json

{
  "access\_token": "eyJhbGciOiJFUzI1N\*\*\*\*\*\*\*\*\*\*HQ\_JoHbcrL4mZK9Xxg",
  "expires\_in": 7200,
  "token\_type": "bearer"
}

```
