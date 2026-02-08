原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/get-token/push-app-ticket

# Push app\_ticket

Used For Third-Party App Activation `app_ticket` Event Push.
Refer To `app_ticket` For Details.[Common Parameters](/documents/app-integration-dev/wps365/server/api-description/noun-description).

## Request Description

| **Request URL** | **<https://openapi.wps.cn/oauth2/ticket/active>** |
| --- | --- |
| **Request Method** | POST |
| **Permission Requirements** | None |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Authorization | string | Yes | Format As:`Bearer {access_token}`, Use:[Third-Party App's access\_token](/documents/app-integration-dev/wps365/server/certification-authorization/get-token/isvapp-app-access-token) |

## Request URL Example

```
[POST] https://openapi.wps.cn/oauth2/ticket/active

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non- 0 Indicates Failure, Refer To[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Information |

## Response Body Example

```
{
  "code": 0
}

```
