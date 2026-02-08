原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/search-file

# File Search

**Label**:`Search Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/files/search> |
| **HTTP Method** | `GET` |
| **API Description** | File Search |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Search Files(App authorization) `kso.file.search`Search Files(User Authorization) `kso.file_search.readwrite`Search Files(User Authorization) `kso.file.search` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| keyword | `string` | No | Search Keywords | - |
| type | `string` | Yes | Search Type | `file_name`, `content`, `all` |
| file\_type | `string` | No | File Type,Default to Search All If Not Provided | `folder`, `file`, `shortcut` |
| file\_exts | `array` | No | File Extension | - |
| drive\_ids | `array` | No | Search Disk List,v7API Supports Array,But No Application Scene Yet | - |
| parent\_ids | `array` | No | Search Directory List | - |
| creator\_ids | `array` | No | Xid,Public Network Only Supports Selecting Whether The File Is Created By Oneself | - |
| modifier\_ids | `array` | No | Editorid | - |
| sharer\_ids | `array` | No | Sharerid | - |
| receiver\_ids | `array` | No | Recipientid | - |
| time\_type | `string` | No | Time range | `ctime`, `mtime`, `otime`, `stime` |
| start\_time | `integer` | No | Minimum Time | - |
| end\_time | `integer` | No | Max Time | - |
| with\_permission | `boolean` | No | Return File Operation Permission | - |
| with\_link | `boolean` | No | Return File Sharing Info | - |
| with\_total | `boolean` | No | Return Total Number of Search Results | - |
| page\_size | `integer` | Yes | Page Size,Maximum Limit for Public Network500 | - |
| page\_token | `string` | No | Next Pagetoken | - |
| channels | `array` | No | Channel Info | - |
| device\_ids | `array` | No | Deviceid | - |
| exclude\_channels | `array` | No | Exclude Channel Info | - |
| exclude\_file\_exts | `array` | No | Exclude File Extensions | - |
| filter\_user\_id | `integer` | No | Creator and Sharer Filter | - |
| file\_ext\_groups | `array` | No | File Group Extensions | - |
| with\_folder | `boolean` | No | Return Folder Files, Expired, Usefile\_typeField Implementation | - |
| with\_drive | `boolean` | No | Return Drive Disk | - |
| order | `string` | No | Sort by | `desc`, `asc` |
| order\_by | `string` | No | Sorting Field | `ctime`, `mtime` |
| scope | `array` | No | Search range | `all`, `share_by_me`, `share_to_me`, `latest`, `personal_drive`, `group_drive`, `recycle`, `customize`, `latest_opened`, `latest_edited` |
| search\_operator\_name | `boolean` | No | Search File Creator or File Sharer | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | The text information readable by humans may vary depending on the language or region. |

## Response Example

```
{
  "data": {
    "items": [
      {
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
        "highlights": {
          "example\_key": [
            "string"
          ]
        },
        "otime": 0
      }
    ],
    "next\_page\_token": "string",
    "total": 0
  },
  "code": 0,
  "msg": "string"
}

```
