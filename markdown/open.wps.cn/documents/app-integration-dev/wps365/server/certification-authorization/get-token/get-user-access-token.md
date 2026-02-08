原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/get-token/get-user-access-token

# Get User access\_token

## Request Description

| **Request URL** | **<https://openapi.wps.cn/oauth2/token>** |
| --- | --- |
| **Request Method** | POST |
| **Permission Requirements** | None |

## Request Header

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/x-www-form-urlencoded` |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| grant\_type | string | Yes | Authorization Type, Use:`authorization_code` |
| client\_id | string | Yes | Apply APPID |
| client\_secret | string | Yes | Apply APPKEY |
| code | string | Yes | Temporary Code Carried During Authorization Link Redirection [View to Getcodemethod](/documents/app-integration-dev/wps365/server/certification-authorization/user-authorization/flow.md) |
| redirect\_uri | string | Yes | For Validation code Corresponding Redirection URL |

## Request URL Example

```
[POST] https://openapi.wps.cn/oauth2/token

```

## Request Body Example

```
// Content-Type: application/x-www-form-urlencoded
// 数据示例

grant_type=authorization_code&client_id=AK2024*********&client_secret=6*********&code=ga**********&redirect_uri=https://test.wps.cn

```

## Successful API Response Body

> 
> 📌 **Please Note:**
> Each `access_token` Validity Duration Is `2 hr`, If `access_token` Not Expired, Can Still Be Used Until Valid `expires_in` Expiration.
> In Actual Development and Integration, the Application Should Maintain the Validity State of `access_token` When Calling the API, Preferably Use the Obtained `access_token`, No Need and Not Recommended to Request and Obtain Every Time `access_token`.
> 
> 
> 

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| access\_token | string | Authorize token |
| expires\_in | integer | Authorize token Validity Duration, Unit: Seconds |
| refresh\_token | string | User Refresh token |
| refresh\_expires\_in | string | User Refresh token Validity Duration, Unit: Seconds |
| token\_type | string | token Type, Typically bearer |

## Failed API Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Error Code. Non- 0 Indicates Failure, Refer To["Status Code Description"](https://open.wps.cn) |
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
