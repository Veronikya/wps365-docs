原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/create-role

# Create Document Permission Role

**Label**:`File Permission Role`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/roles/create](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/roles/create) |
| **HTTP Method** | `POST` |
| **API Description** | Add a Permission Role, once the role is defined, it can be used for file authorization. File Permission Role refers to a collection of file operation permissions, common ones are Editable/Viewable/Commentable. Allow customization of Permission Role in Drive |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idRepresents Driveid, Refer to drive.list\_drivesAPI Returnsdata.items[?].id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| name | `string` | Yes | Role Name |
| permission\_bits | `object` | No | File Operation Permission |
| permissions | `object` | No | Permissions |
| type | `string` | No | Role Type枚举值：presetcustomfile\_custom |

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

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Role |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information depending on the language or region. |

## Response Body Example

```
{
  "data": {
    "id": "string",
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
    },
    "type": "preset"
  },
  "code": 0,
  "msg": "string"
}

```
