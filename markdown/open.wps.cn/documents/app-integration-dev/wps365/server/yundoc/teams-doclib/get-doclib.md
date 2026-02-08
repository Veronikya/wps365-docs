原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/teams-doclib/get-doclib

# Retrieve WPS Teams Document Library Information

Retrieve WPS Teams Document Library Information

**Label**To provide you with an accurate translation, please input the text you would like translated into English.`Document Library`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | <https://openapi.wps.cn/v7/doclib/meta> |
| **HTTP Method** | `GET` |
| **Interface Description** | Access Document Library(Team Space)Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Requirements** | Query and Manage Document Library(App authorization) `kso.doclib.readwrite`Query and Manage Document Library(User Authorization) `kso.doclib.readwrite`Search Document Library(User Authorization) `kso.doclib.read` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Docs Driveid | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Document Library Model |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information depending on the language or region. |

## Response Body Example

```
{
  "data": {
    "drive": {
      "allotee\_id": "string",
      "allotee\_type": "user",
      "company\_id": "string",
      "created\_by": {
        "avatar": "string",
        "company\_id": "string",
        "id": "string",
        "name": "string",
        "type": "user"
      },
      "ctime": 0,
      "description": "string",
      "ext\_attrs": [
        {
          "name": "string",
          "value": "string"
        }
      ],
      "id": "string",
      "mtime": 0,
      "name": "string",
      "quota": {
        "deleted": 0,
        "remaining": 0,
        "total": 0,
        "used": 0
      },
      "source": "string",
      "status": "inuse"
    },
    "group": {
      "avatar": "string",
      "company\_id": "string",
      "creator\_id": "string",
      "ctime": 0,
      "dept\_id": "string",
      "description": "string",
      "id": "string",
      "mail": "string",
      "member\_total": 0,
      "mtime": 0,
      "name": "string",
      "owner\_id": "string",
      "source": "string",
      "status": "enable",
      "type": "normal"
    },
    "pinned": true,
    "user\_role": "readonly"
  },
  "code": 0,
  "msg": "string"
}

```
