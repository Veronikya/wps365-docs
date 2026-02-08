原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/get-user-file-permissions

# Get User File Operation Permissions

**Label**:`File permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/permissions/acl](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/permissions/acl) |
| **HTTP Method** | `GET` |
| **Interface Description** | One or more users can perform certain operations on files, such as copying/moving/deleting, etc. These operations are usually displayed as entry options in the file right-click menu. |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Requirements** | Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite`Query File Permissions(User Authorization) `kso.file_permission.read` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idIndicates Diskid, Referencedrive.v7\_list\_drivesInterface Returnsdata.items[?].id | - |
| file\_id | `string` | Yes | file\_idIndicates Fileid,Referencedrive.v7\_list\_filesInterface Returnsdata.items[?].id, Supports Transmission0, Indicates Root Directory of Disk | - |

## Query Parameter (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| user\_ids | `string` | Yes | UseridList,In','Split | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information which may return different text based on different languages or regions. |

## Response Body Example

```
{
  "data": {
    "items": [
      {
        "permission\_bits": {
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
        "user\_id": "string"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
