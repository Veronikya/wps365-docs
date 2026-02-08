原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/forms/update-meta

# Update Table Metadata

**Label**:`Multi-dimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/forms/{view\_id}/meta](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/forms/%7Bview_id%7D/meta) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirement** | Manage Multi-dimensional Tables(App authorization) `kso.dbsheet.readwrite`Manage Multi-dimensional Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| sheet\_id | `integer` | Yes | Data Table ID | - |
| view\_id | `string` | Yes | Form View ID | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| description | `string` | No | Form View Description |
| name | `string` | No | Form View Name |

## Request Body Sample

```
{
  "description": "string",
  "name": "string"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text for different languages or regions. |

## Response Body Sample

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
