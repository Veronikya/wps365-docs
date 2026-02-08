原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/get-token/isvapp-tenant-access-token

# Third-party application obtains tenant'saccess\_token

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
| grant\_type | string | Yes | Authorization type, use:`client_credentials` |
| client\_id | string | Yes | Apply APPID |
| client\_secret | string | Yes | Apply APPKEY |
| app\_ticket | string | Yes | Obtained app\_ticket, regarding app\_ticket For detailed introduction, please refer to[Common Parameters](/documents/app-integration-dev/wps365/server/api-description/noun-description) |
| company\_id | string | Yes | Enterprise id |

## Request URL Example

```
[POST] https://openapi.wps.cn/oauth2/token

```

## Request Body Example

```
// Content-Type: application/x-www-form-urlencoded
// 数据示例

grant_type=client_credentials&client_id=AK2024*********&client_secret=6*********&app_ticket=Ok**********S&company_id=L*****

```

## Successful Interface Response Body

> 
> 📌 **Please note:**
> Each `access_token` valid duration is `2 hr`, if `access_token` not expired, it can still be used until the expiration date `expires_in` ends.
> In actual development and connection, the application should maintain `access_token` valid status. When calling the interface, give priority to the already obtained `access_token`, it is unnecessary and not recommended to request and obtain it each time `access_token`.
> 
> 
> 

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| access\_token | string | Authorize token |
| expires\_in | integer | Valid duration, unit: seconds |
| token\_type | string | token Type, generally bearer |

## Failed Interface Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Error code. Non- 0 indicates failure, refer to[State Code Description](https://open.wps.cn) |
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
