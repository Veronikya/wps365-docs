原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/get-file-list

# Get Subfile List

**Label**Please provide the text you would like to be translated.`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/children](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bparent_id%7D/children) |
| **HTTP Method** | `GET` |
| **Interface Description** | Get Subfile List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Request** | Search and Manage Files(App authorization) `kso.file.readwrite`Query Document(App authorization) `kso.file.read`Search and Manage Files(User Authorization) `kso.file.readwrite`Query Document(User Authorization) `kso.file.read` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Driver Diskid | - |
| parent\_id | `string` | Yes | Folderid(In Root Directory)0) | - |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| with\_permission | `boolean` | No | Return File Operation Permissions? | - |
| with\_ext\_attrs | `boolean` | No | Return File Extension Attributes | - |
| filter\_exts | `string` | No | Filter Criteria,File extensions are separated by commas, no space needed, all extensions in lowercase.,No input or empty string means no filter. | - |
| filter\_type | `object` | No | Filter by File Type, for example:file,folder,shortcutWait | - |
| order | `string` | No | Sort Order: Ascending and Descending | `desc`, `asc` |
| order\_by | `string` | No | Sort Fields | `ctime`, `mtime`, `dtime`, `fname`, `fsize` |
| page\_size | `integer` | Yes | Page Size,The maximum limit for public network is500 | - |
| page\_token | `string` | No | Paginationtoken | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | User-readable text information, may return different text information according to different languages or regions. |

## Response Body Example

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
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
