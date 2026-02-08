原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/session-management/user-logout

# User Logout

Invoke This API to Logout WPS 365 User Login State

**Label**:`Contacts`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/users/batch_logout> |
| **HTTP Method** | `POST` |
| **API Description** | Batch Logout Specifieduser\_idEnterprise Members |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Requirements** | Query and Manage Address Book Information(App authorization) `kso.contact.readwrite`Query Address Book Information(App authorization) `kso.contact.read` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| user\_ids | `array[string]` | Yes | user\_idList |

## Request Body Example

```
{
  "user\_ids": [
    "string"
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information according to different languages or regions. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
