原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/list-permission

# List Custom Roles

**Label**:`Multi-dimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions) |
| **HTTP Method** | `GET` |
| **API Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage Multi-dimensional Spreadsheets(App authorization) `kso.dbsheet.readwrite`Search Multi-dimensional Spreadsheets(App authorization) `kso.dbsheet.read`Manage Multi-dimensional Spreadsheets(User Authorization) `kso.dbsheet.readwrite`Search Multi-dimensional Spreadsheets(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Readable Text Information, May Return Different Text Based On Language Or Region. |

## Response Body Example

```
{
  "data": {
    "permissions": [
      {
        "cloud\_permission\_id": 0,
        "permission\_alias\_name": "string",
        "permission\_name": "string",
        "permission\_type": "system",
        "user\_acl": {
          "comment": 0,
          "copy": 0,
          "download": 0,
          "edit\_share": 0,
          "history": 0,
          "manage\_perm": 0,
          "print": 0,
          "read": 0,
          "rename": 0,
          "saveas": 0,
          "share": 0,
          "update": 0
        }
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
