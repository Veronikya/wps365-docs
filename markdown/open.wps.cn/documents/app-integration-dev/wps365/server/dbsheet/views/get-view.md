原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/views/get-view

# Get View

**Label**:`Pivot Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/views/{view\_id}](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/views/%7Bview_id%7D) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signing Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage Pivot Tables(App authorization) `kso.dbsheet.readwrite`Query Pivot Tables(App authorization) `kso.dbsheet.read`Manage Pivot Tables(User Authorization) `kso.dbsheet.readwrite`Query Pivot Tables(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| sheet\_id | `integer` | Yes | Data Table ID | - |
| view\_id | `string` | Yes | Views ID | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information based on language or region. |

## Response Body Example

```
{
  "data": {
    "view": {
      "id": "string",
      "name": "string",
      "records\_count": 0,
      "type": "string"
    }
  },
  "code": 0,
  "msg": "string"
}

```
