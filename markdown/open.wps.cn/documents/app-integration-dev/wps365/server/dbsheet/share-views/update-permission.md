原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/share-views/update-permission

# Modify Sharing Permissions

**Label**:`[PivotTable]`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/{sheet\_id}/views/{view\_id}/sharedlinks/{share\_id}/update](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/views/%7Bview_id%7D/sharedlinks/%7Bshare_id%7D/update) |
| **HTTP Method** | `POST` |
| **API Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Strategy** | None |
| **Permission Requirement** | Manage PivotTable(App authorization) `kso.dbsheet.readwrite`Manage PivotTable(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| sheet\_id | `integer` | Yes | Data Table ID | - |
| view\_id | `string` | Yes | Views ID | - |
| share\_id | `string` | Yes | Share ID | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| permission | `string` | Yes | Sharing Permission,edit: Editable,read: Can View |
| share\_to | `string` | Yes | Sharing Scope,anyone: Everyone,company: Members Within Company,assigned: Specific people |

## Request Body Example

```
{
  "permission": "string",
  "share\_to": "string"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Return Different Text Information Based on Different Languages or Regions. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
