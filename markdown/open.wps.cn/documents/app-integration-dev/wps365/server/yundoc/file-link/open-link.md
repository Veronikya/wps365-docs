原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-link/open-link

# Enable File Sharing

Enable File Sharing

**Label**Please provide the text that needs to be translated.`@string/public_file`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/open\_link](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/open_link) |
| **HTTP Method** | `POST` |
| **Interface Description** | Enable File Sharing |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permissions Request** | Manage and View File Sharing(App authorization) `kso.file_link.readwrite`Manage and View File Sharing(User Authorization) `kso.file_link.readwrite` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| opts | `object` | No | Link Options |
| role\_id | `string` | Yes | Permission Role |
| scope | `string` | Yes | Link Permission Scope, anyone:Everyone,company:Enterprise Only users:Assign User.anyonePublic Network Only Supportedlogin\_usersPrivate Support Only枚举值：anyonecompanyusers |

## Request Body Example

```
{
  "opts": {
    "allow\_perm\_apply": true,
    "check\_code": "string",
    "close\_after\_expire": true,
    "expire\_period": 0,
    "expire\_time": 0
  },
  "role\_id": "string",
  "scope": "anyone"
}

```

## Response Body(Response)

**HTTPStatus Code** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Link Metadata |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information depending on the language or region. |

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
    "drive\_id": "string",
    "file\_id": "string",
    "id": "string",
    "mtime": 0,
    "opts": {
      "allow\_perm\_apply": true,
      "check\_code": "string",
      "close\_after\_expire": true,
      "expire\_period": 0,
      "expire\_time": 0
    },
    "role\_id": "string",
    "scope": "anyone",
    "status": "open",
    "url": "string"
  },
  "code": 0,
  "msg": "string"
}

```
