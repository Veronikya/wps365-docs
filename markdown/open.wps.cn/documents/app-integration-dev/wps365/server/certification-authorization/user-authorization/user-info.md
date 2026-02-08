原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/user-authorization/user-info

# Get User Information

Get User Information

## Request Description

| **Request URL** | **<https://openapi.wps.cn/v7/users/current>** |
| --- | --- |
| **Request Method** | GET |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Query User Basic Information (User Authorization) `kso.user_base.read` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date in format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Token, format is:`Bearer {access_token}` |

## Request URL Example

```
[GET] https://openapi.wps.cn/v7/users/current

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non- 0 indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ avatar | string | Avatar URL |
| ∟ company\_id | string | Enterprise id |
| ∟ id | string | User id |
| ∟ user\_name | string | Alias |
| more | object | More Error Information |

## Response Body Example

```
{
  "data": {
    "avatar": "string",
    "company\_id": "string",
    "id": "string",
    "user\_name": "string"
  },
  "msg": "string",
  "code": 0
}

```
