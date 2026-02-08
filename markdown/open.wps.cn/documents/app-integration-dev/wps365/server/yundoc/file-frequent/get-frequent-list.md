原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-frequent/get-frequent-list

# Get Frequent List

**Label**Please provide the text you would like translated from Simplified Chinese to English.`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | <https://openapi.wps.cn/v7/drive_freq/items> |
| **HTTP Method** | `GET` |
| **Interface Description** | Get Frequent List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Request** | Query and Manage Files(App authorization) `kso.file.readwrite`Search File(App authorization) `kso.file.read`Query and Manage Files(User Authorization) `kso.file.readwrite`Search File(User Authorization) `kso.file.read` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| with\_permission | `boolean` | No | Return File Operation Permissions? | - |
| with\_link | `boolean` | No | Return File Sharing Information? | - |
| page\_size | `integer` | Yes | Request Size | - |
| page\_token | `string` | No | Next Pagetoken | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-Readable Text, May Return Different Text Depending on Language or Region. |

## Response Body Example

```
{
  "data": {
    "items": [
      {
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
        "file": {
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
          "shared": true,
          "size": 0,
          "type": "folder",
          "version": 0
        },
        "file\_src": {
          "name": "string",
          "path": "string",
          "type": "link"
        },
        "object\_type": "file",
        "position": 0
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
