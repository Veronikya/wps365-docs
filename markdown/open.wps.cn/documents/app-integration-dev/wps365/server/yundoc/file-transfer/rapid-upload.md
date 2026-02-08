原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-transfer/rapid-upload

# Instant File Transfer

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/rapid\_upload](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bparent_id%7D/rapid_upload) |
| **HTTP Method** | `POST` |
| **Interface Description** | Instant File Transfer(Public Network Currently Supports Files 1MB And Larger, But Does Not Guarantee That The Uploaded File Can Be Instantly Transferred. For More Information On Public Network, Refer To The Document <https://365.kdocs.cn/l/crFv0h0JW5oU>) |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirement** | Query And Manage Files(App authorization) `kso.file.readwrite`Query And Manage Files(User Authorization) `kso.file.readwrite` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Driveid | - |
| parent\_id | `string` | Yes | Folderid(Root Directory Is0) | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| display\_size | `integer` | No | Displayed File Size, Must Not Be Smaller Than The Actual Size Of The File, Used To Calculate File Space Usage, File Information Display, And File Size Sorting, If This Field Is Empty, The Actual File Size Is Used By Default |
| file\_id | `string` | No | Specify File For Update Uploadid(Not Recommended To Use Instant Transfer For Edit Update Scenario) |
| hashes | `array[object]` | Yes | File Hash Information, Used To Determine Whether Instant Transfer Is Supported,Currently Only Supportssha256 |
| name | `string` | No | File Name(Ignore When Updating File) |
| on\_name\_conflict | `string` | No | File Name Conflict Handling Method When Creating(Public Network Currently Supportsrenameandoverwrite), Default Not Passed Asrename枚举值：failrenameoverwritereplace |
| parent\_path | `array[string]` | No | This Parameter Is Used To Specify The Relative Path Relative To The Current File Directory. Each Element In The Array Represents A Path Name, Not A PathIDIf the specified path does not exist, the system will automatically create it. |
| proof | `object` | No | Instant File Transfer RequestproofParameter,Public Network Required |
| size | `integer` | Yes | Actual Size of the File |

## Request Body Example

```
{
  "display\_size": 0,
  "file\_id": "string",
  "hashes": [
    {
      "sum": "string",
      "type": "sha256"
    }
  ],
  "name": "string",
  "on\_name\_conflict": "fail",
  "parent\_path": [
    "string"
  ],
  "proof": {
    "code": "string",
    "token": "string"
  },
  "size": 0
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information may return different text information depending on the language or region. |

## Response body example

```
{
  "data": {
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
  "code": 0,
  "msg": "string"
}

```
