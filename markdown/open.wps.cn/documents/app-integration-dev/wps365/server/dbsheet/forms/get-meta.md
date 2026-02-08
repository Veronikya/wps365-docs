原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/forms/get-meta

# Get Sheet Metadata

**Label**:`PivotTable`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/forms/{view\_id}/meta](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/forms/%7Bview_id%7D/meta) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage PivotTables(App authorization) `kso.dbsheet.readwrite`Query PivotTables(App authorization) `kso.dbsheet.read`Manage PivotTables(User Authorization) `kso.dbsheet.readwrite`Query PivotTables(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| sheet\_id | `integer` | Yes | Data Table ID | - |
| view\_id | `string` | Yes | Form View ID | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information based on different languages or regions. |

## Response Body Example

```
{
  "data": {
    "description": "string",
    "name": "string"
  },
  "code": 0,
  "msg": "string"
}

```
