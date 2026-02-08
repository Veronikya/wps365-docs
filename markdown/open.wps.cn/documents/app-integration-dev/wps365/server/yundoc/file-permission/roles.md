原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/roles

# Get Document Permission Role List

**Label**:`File Permission Role`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/roles](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/roles) |
| **HTTP Method** | `GET` |
| **Interface Description** | Get Document Permission Role List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite`Query File Permissions(User Authorization) `kso.file_permission.read` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idRepresent DriveidReference drive.list\_drivesInterface Returnsdata.items[?].id | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Role List |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Return Different Text Information Depending on Language or Region. |

## Response Body Example

```
{
  "data": {
    "items": [
      {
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
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
