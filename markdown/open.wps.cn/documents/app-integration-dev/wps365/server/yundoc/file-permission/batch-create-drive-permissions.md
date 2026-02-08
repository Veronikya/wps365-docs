原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/batch-create-drive-permissions

# Batch Disk Authorization

**Label**:`Files-Permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/permissions/batch\_create](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/permissions/batch_create) |
| **HTTP Method** | `POST` |
| **Interface Description** | Applicable to Public Cloud, batch create permissions for the disk. If the authorization subject already exists, the corresponding permission role will be updated. When adding authorization outside the team, sharing must be enabled in advance, refer to interfacedrive.open\_drive\_link |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting** | None |
| **Permission Requirements** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idRepresents the Diskid, refer todrive.v7\_list\_drivesInterface Returnsdata.items[?].id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| overwrite | `boolean` | No | Include Subfiles |
| role\_id | `string` | Yes | Permission Role. View Only/View/Comment/Edit/Manage Permitted (Pass Parameter for Interface: View Permittedviewable, View Onlyview\_only, Edit Permittededitable, Comment Permittedcommentable, Manage Permittedmanageable, Share Permittedshareable(Private Cloud), Access Deniedprohibited(Private Cloud)) and Custom Permission Roles (For custom permission roles, please obtain the permission role listv7\_list\_drive\_rolesGetrole\_id;) |
| subjects | `array[object]` | Yes | Authorization Subject List, Limit200个 |

## Request Body Example

```
{
  "overwrite": true,
  "role\_id": "string",
  "subjects": [
    {
      "member\_tag": "string",
      "subject\_id": "string",
      "subject\_type": "company"
    }
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information according to different languages or regions. |

## Response body example

```
{
  "code": 0,
  "msg": "string"
}

```
