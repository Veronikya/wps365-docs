原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/forms/update-fields

# Update Form Issue

**Label**Sample: `Multi-dimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/forms/{view\_id}/fields/{field\_id}/update](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/forms/%7Bview_id%7D/fields/%7Bfield_id%7D/update) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Multi-dimensional Tables(App authorization) `kso.dbsheet.readwrite`Manage Multi-dimensional Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| sheet\_id | `integer` | Yes | Data Table ID | - |
| view\_id | `string` | Yes | Form View ID | - |
| field\_id | `string` | Yes | Field ID | - |

## Request Body(Body)

\*\*Request Body Format: \*\* `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| description | `string` | No | Field Description |
| pre\_field\_id | `string` | No | Position of Previous Field for Update ID Position for Updating Current Field. If this field is an empty string, it indicates positioning the field as the first |
| required | `boolean` | No | Required |
| title | `string` | No | Filed Title |

## Request Body Example

```
{
  "description": "string",
  "pre\_field\_id": "string",
  "required": true,
  "title": "string"
}

```

## Response Body(Response)

\*\*HTTPStatus Code: \*\* `200`  

\*\*Response Body Format: \*\* `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may vary depending on language or region. |

## Response Body Example

```
{
  "data": {
    "description": "string",
    "pre\_field\_id": "string",
    "required": true,
    "title": "string"
  },
  "code": 0,
  "msg": "string"
}

```
