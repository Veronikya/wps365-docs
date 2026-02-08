原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/share-views/enable-share

# Open Share View

**Label**:`[PivotTable]`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/views/{view\_id}/sharedlinks/open](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/views/%7Bview_id%7D/sharedlinks/open) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage PivotTable(App authorization) `kso.dbsheet.readwrite`Manage PivotTable(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| sheet\_id | `integer` | Yes | Data Table ID | - |
| view\_id | `string` | Yes | Views ID | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| permission | `string` | Yes | Sharing Permission,edit: Editable,read: Can View |
| share\_to | `string` | Yes | Sharing Scope,anyone: Everyone,company: Members Within Enterprise,assigned: Specific people |
| view\_type | `string` | Yes | View Type, Table: G0, Form: F0, Dashboard: D0 |

## Request Body Example

```
{
  "permission": "string",
  "share\_to": "string",
  "view\_type": "string"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information for different languages or regions. |

## Response Body Example

```
{
  "data": {
    "share\_id": "string"
  },
  "code": 0,
  "msg": "string"
}

```
