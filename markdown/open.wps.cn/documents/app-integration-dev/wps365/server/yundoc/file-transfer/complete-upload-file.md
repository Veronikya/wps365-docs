原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-transfer/complete-upload-file

# File Upload Complete

Upload Files in Three Steps:
1Use[Request File Upload Information](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file)Interface, Get Information Needed to Upload File
2Build Using Information from the Interface Response Body HTTP Request, Upload Physical File to Cloud Storage
📌 **3Use[File Upload Complete](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/complete-upload-file)Interface, Submit Upload Completion Information**

**Label**It seems like there was an issue with the text element. Could you please provide the text you would like me to translate?`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/commit\_upload](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bparent_id%7D/commit_upload) |
| **HTTP Method** | `POST` |
| **Interface Description** | This is the third step of uploading3After uploading the physical file, submit the upload information to complete the upload. |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Request** | Search and Manage Files(App authorization) `kso.file.readwrite`Search and Manage Files(User Authorization) `kso.file.readwrite` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| parent\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| id | `string` | No | Upload Identifier, Outdated Parameter, Should Beupload\_id |
| upload\_id | `string` | No | Upload LabelPublic Network Required |

## Request Body Example

```
{
  "upload\_id": "string"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, Different Information May Be Returned for Different Languages or Regions. |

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
