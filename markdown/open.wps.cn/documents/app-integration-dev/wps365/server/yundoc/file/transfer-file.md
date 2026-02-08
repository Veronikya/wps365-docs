原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/transfer-file

# Transfer File Owner

**Label**It seems the text for translation is missing. Please provide the text you would like me to translate.`Files`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/transfer\_owner](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/transfer_owner) |
| **HTTP Method** | `POST` |
| **Interface Description** | Transfer File Owner,The owner is the file creator. |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Limit Frequency Strategy** | None |
| **Permission Request** | Query and Manage Files(App authorization) `kso.file.readwrite`Query and Manage Files(User Authorization) `kso.file.readwrite` |

## Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Driver Diskid | - |
| file\_id | `string` | Yes | Filesid | - |

## Request Body(Body)

**Request body format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| account\_id | `string` | Yes | Recipient Accountid |

## Request Body Example

```
{
  "account\_id": "string"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, Which May Return Different Text Information According To Different Languages Or Regions. |

## Response Body Example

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
