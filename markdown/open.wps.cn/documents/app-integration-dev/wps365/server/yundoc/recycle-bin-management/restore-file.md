原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/recycle-bin-management/restore-file

# Restore Recycle Bin Files

Restore Recycle Bin Files

**Label**Please provide the text content to be translated.`Files` `Recycle bin`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/deleted\_files/{file\_id}/restore](https://openapi.wps.cn/v7/deleted_files/%7Bfile_id%7D/restore) |
| **HTTP Method** | `POST` |
| **Interface Description** | Restore Recycle Bin Files |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Strategy** | None |
| **Permission Request** | Recycle Bin Management and Queries(App authorization) `kso.deleted_file.readwrite`Recycle Bin Management and Queries(User Authorization) `kso.deleted_file.readwrite` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Selectable Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes |  | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**The format of the response body:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information depending on the language or region. |

## Response Example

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
