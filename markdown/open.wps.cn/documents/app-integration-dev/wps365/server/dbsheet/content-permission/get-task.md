原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/get-task

# Get Asynchronous Task Results

**Label**:`PivotTable`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions/async\_tasks/{task\_id}/query](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions/async_tasks/%7Btask_id%7D/query) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage PivotTables(App authorization) `kso.dbsheet.readwrite`Query PivotTables(App authorization) `kso.dbsheet.read`Manage PivotTables(User Authorization) `kso.dbsheet.readwrite`Query PivotTables(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |
| task\_id | `string` | Yes | Asynchronous Taskid | - |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| task\_type | `unknown` | Yes | Asynchronous Task Type | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different textual information in different languages or regions. |

## Response Example

```
{
  "data": {
    "process\_result": "string",
    "status": "running"
  },
  "code": 0,
  "msg": "string"
}

```
