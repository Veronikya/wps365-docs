原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/batch-get-file-info

# Batch Retrieve File Information

**Label**Please provide the text you would like to have translated.`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | <https://openapi.wps.cn/v7/files/batch_get> |
| **HTTP Method** | `GET` |
| **Interface Description** | According tofile\_id(s)Batch Retrieve File Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Request** | Search and Manage Files(App authorization) `kso.file.readwrite`Search File(App authorization) `kso.file.read`Search and Manage Files(User Authorization) `kso.file.readwrite`Search File(User Authorization) `kso.file.read` |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Selectable Value |
| --- | --- | --- | --- | --- |
| file\_ids | `array` | Yes | FilesIDList | - |
| with\_permission | `boolean` | No | Return File Operation Permissions? | - |
| with\_ext\_attrs | `boolean` | No | Return File Extension Attributes? | - |
| with\_drive | `boolean` | No | Return to File Ownership?driveInformation | - |
| mode | `string` | No | Batch Result Retrieval Mode. (Default)fastfail-Fail Fast, Terminate Immediately Upon Error and Returndetailed-Return Details, Continue Execution on Error, and Finally Return a Collection of Successful Files and a Failure List. | `fastfail`, `detailed` |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Batch Retrieve Full List of File Information |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Return Different Text Information Depending On Language Or Region. |

## Response Body Example

```
{
  "data": {
    "failures": [
      {
        "err\_code": 0,
        "err\_msg": "string",
        "object\_id": "string"
      }
    ],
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
    ]
  },
  "code": 0,
  "msg": "string"
}

```
