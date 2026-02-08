原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-link/get-send-link-list

# Get Sent Share Link List

Get Sent Share Link List

**Label**:`@string/public_file`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/links/send> |
| **HTTP Method** | `GET` |
| **Interface Description** | Get”Shared by Me“Share List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage File Shares(App authorization) `kso.file_link.readwrite`Query and Manage File Shares(User Authorization) `kso.file_link.readwrite` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| with\_permission | `boolean` | No | Return File Operation Permissions | - |
| with\_drive | `boolean` | No | ReturndriveInformation | - |
| page\_size | `integer` | Yes | Page Size,Maximum Limit on Public Network500 | - |
| page\_token | `string` | No | Next Pagetoken | - |
| order\_by | `object` | No | Sort Field, Default Ismtime, Nonedtime | - |
| order | `object` | No | Sort Order, Default Isdesc | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| No dataNo data |

## Response body example

```
{
  "data": {
    "items": [
      {
        "created\_by": {
          "avatar": "string",
          "company\_id": "string",
          "id": "string",
          "name": "string",
          "type": "user"
        },
        "ctime": 0,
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
        "drive\_id": "string",
        "ext\_attrs": [
          {
            "name": "string",
            "value": "string"
          }
        ],
        "hash": {
          "sum": "string",
          "type": "sha256"
        },
        "id": "string",
        "link\_id": "string",
        "link\_url": "string",
        "modified\_by": {
          "avatar": "string",
          "company\_id": "string",
          "id": "string",
          "name": "string",
          "type": "user"
        },
        "mtime": 0,
        "name": "string",
        "parent\_id": "string",
        "permission": {
          "comment": true,
          "copy": true,
          "copy\_content": true,
          "delete": true,
          "download": true,
          "history": true,
          "list": true,
          "move": true,
          "new\_empty": true,
          "perm\_ctl": true,
          "preview": true,
          "print": true,
          "rename": true,
          "saveas": true,
          "secret": true,
          "share": true,
          "update": true,
          "upload": true
        },
        "size": 0,
        "type": "folder",
        "version": 0
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
