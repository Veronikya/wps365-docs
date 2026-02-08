原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/teams-doclib/get-doclib-list

# Retrieve Team Document Library List

Retrieve Document Library (Team Documents) List

**Label**Please provide the text that needs translation.`Document Library`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | <https://openapi.wps.cn/v7/doclibs> |
| **HTTP Method** | `GET` |
| **Interface Description** | Access Document Library(Team Space)List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Request** | Query and Manage Document Library(App authorization) `kso.doclib.readwrite`Query and Manage Document Library(User Authorization) `kso.doclib.readwrite`Search Document Library(User Authorization) `kso.doclib.read` |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| page\_size | `integer` | Yes | Page Size,Public network limit is100 | - |
| page\_token | `string` | No | Paginationtoken | - |
| user\_role | `array` | No | Filter Group By User Role In Document Library,ByctimeBack,Pin Not Effective | `readonly`, `normal`, `admin`, `owner` |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Get Team Document Library List Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text based on language or region. |

## Response Body Example

```
{
  "data": {
    "items": [
      {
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
