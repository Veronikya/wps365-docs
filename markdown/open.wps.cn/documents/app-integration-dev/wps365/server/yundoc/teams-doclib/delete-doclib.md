原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/teams-doclib/delete-doclib

# Delete Document Library

Delete Document Library (Team Document)

**Label**:`Document Library`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/doclib/delete> |
| **HTTP Method** | `POST` |
| **Interface Description** | Delete Document Library(Team Space) |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Query and Manage Document Library(App authorization) `kso.doclib.readwrite`Query and Manage Document Library(User Authorization) `kso.doclib.readwrite` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| drive\_id | `string` | Yes | Document Library Driveid |

## Request Body Example

```
{
  "drive\_id": "string"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information according to different languages or regions. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
