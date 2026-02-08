原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/forms/list-fields

# List Form Issues

**Label**-`Multi-Dimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/forms/{view\_id}/fields](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/forms/%7Bview_id%7D/fields) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Multi-Dimensional Sheets(App authorization) `kso.dbsheet.readwrite`Query Multi-Dimensional Sheets(App authorization) `kso.dbsheet.read`Manage Multi-Dimensional Sheets(User Authorization) `kso.dbsheet.readwrite`Query Multi-Dimensional Sheets(User Authorization) `kso.dbsheet.read` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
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
| msg | `string` | Human-readable text that may return different information depending on the language or region. |

## Response Body Example

```
{
  "data": {
    "form\_fields": [
      {
        "description": "string",
        "field\_id": "string",
        "required": true,
        "title": "string"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
