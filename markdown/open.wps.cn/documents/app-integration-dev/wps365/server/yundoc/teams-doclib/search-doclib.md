原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/teams-doclib/search-doclib

# Search Team Document Library

**Label**Please provide the text you would like to have translated.`Document Library`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request Address** | <https://openapi.wps.cn/v7/doclib/search> |
| **HTTP Method** | `GET` |
| **Interface Description** | Search Document Library |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Request** | Query and Manage Document Library(App authorization) `kso.doclib.readwrite`Search Document Library(App authorization) `kso.doclib.read`Query and Manage Document Library(User Authorization) `kso.doclib.readwrite`Search Document Library(User Authorization) `kso.doclib.read` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| page\_size | `integer` | Yes | Page Size | - |
| page\_token | `string` | No | Paginationtoken | - |
| company\_id | `string` | Yes | CorporateID | - |
| keyword | `string` | Yes | Search Keywords | - |
| group\_type | `object` | No | Type | - |
| group\_source | `array` | No | Source | - |
| with\_total | `boolean` | No | Show Total Count of Search Results? | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Search Team Document Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information based on different languages or regions. |

## Response Body Example

```
{
  "data": {
    "items": [
      {
        "highlights": {
          "example\_key": [
            "string"
          ]
        },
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
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
