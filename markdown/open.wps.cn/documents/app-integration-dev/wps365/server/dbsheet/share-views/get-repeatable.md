原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/share-views/get-repeatable

# Check if the form view can be submitted repeatedly

**Label**:`[Multi-dimensional Table]`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/views/{view\_id}/sharedlinks/{share\_id}/settings](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/views/%7Bview_id%7D/sharedlinks/%7Bshare_id%7D/settings) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage Multi-dimensional Table(App authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Table(App authorization) `kso.dbsheet.read`Manage Multi-dimensional Table(User Authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Table(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| sheet\_id | `integer` | Yes | Data Table ID | - |
| view\_id | `string` | Yes | Views ID | - |
| share\_id | `string` | Yes | Share ID | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information according to different languages or regions. |

## Response Body Example

```
{
  "data": {
    "repeatable": true
  },
  "code": 0,
  "msg": "string"
}

```
