原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/update-role

# Update Document Permission Role

**Label**:`File Permission Role`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/roles/{role\_id}/update](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/roles/%7Brole_id%7D/update) |
| **HTTP Method** | `POST` |
| **Interface Description** | Update Document Permission Role |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirement** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idIndicating DiskidReferencedrive.list\_drivesInterface Returndata.items[?].id | - |
| role\_id | `string` | Yes | role\_idIndicating Permission Roleid,Reference Referencedrive.list\_rolesInterface Returndata.imems[?].id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| name | `string` | No | Role Name |
| permission\_bits | `object` | No | File Operation Permission |
| permissions | `object` | No | Permissions |

## Request Body Example

```
{
  "name": "string",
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
  }
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text message that may return different text information depending on language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
