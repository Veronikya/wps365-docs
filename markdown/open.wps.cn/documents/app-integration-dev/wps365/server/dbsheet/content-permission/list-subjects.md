原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/list-subjects

# List Members

**Label**;`Multi-Dimensional Table`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions/subjects](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions/subjects) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage Multi-Dimensional Tables(App authorization) `kso.dbsheet.readwrite`Query Multi-Dimensional Tables(App authorization) `kso.dbsheet.read`Manage Multi-Dimensional Tables(User Authorization) `kso.dbsheet.readwrite`Query Multi-Dimensional Tables(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |

## Query Parameter (Query)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| cloud\_permission\_id | `integer` | Yes | Cloud Permissionsid | - |
| permission\_type | `string` | Yes | Permission Group Type | `system`, `team_custom`, `content_custom` |
| alias\_name | `string` | No | Permission Alias (Unavailablepermission\_idPass This Item) | `manageable`, `viewable`, `editable` |
| page\_token | `string` | No | Pagination Start Position Indicator, Can Be Left Unsent For Initial Page Requests, Default Pagination Number20个item | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human Readable Text Information, May Return Different Text Information Depending on Different Languages or Regions. |

## Response Body Example

```
{
  "data": {
    "next\_page\_token": "string",
    "subjects": [
      {
        "company\_id": "string",
        "subject\_avatar": "string",
        "subject\_id": "string",
        "subject\_name": "string",
        "subject\_type": "user"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
