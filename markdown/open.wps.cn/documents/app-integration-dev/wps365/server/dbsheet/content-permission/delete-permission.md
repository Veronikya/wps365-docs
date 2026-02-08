原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/delete-permission

# Delete Custom Role

**Label**:`PivotTable`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions/delete/async\_tasks/create](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions/delete/async_tasks/create) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage PivotTables(App authorization) `kso.dbsheet.readwrite`Manage PivotTables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| cloud\_permission\_id | `integer` | Yes | Cloud Permission Group to Deleteid |
| replace\_cloud\_permission\_id | `integer` | Yes | Replaced Cloud Permissionid |
| replace\_permission\_type | `string` | Yes | Replacement Permission Group Type枚举值：systemteam\_customcontent\_custom |

## Request Body Example

```
{
  "cloud\_permission\_id": 0,
  "replace\_cloud\_permission\_id": 0,
  "replace\_permission\_type": "system"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text message that may return different messages for different languages or regions. |

## Response Body Example

```
{
  "data": {
    "task\_id": "string",
    "task\_type": {}
  },
  "code": 0,
  "msg": "string"
}

```
