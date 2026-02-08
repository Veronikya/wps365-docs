原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/dashboards/copy-dashboard

# Copy dashboard

**Label**:`Multidimensional Tables`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/dashboards/{dashboard\_id}/copy](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/dashboards/%7Bdashboard_id%7D/copy) |
| **HTTP Method** | `POST` |
| **API Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Multidimensional Spreadsheets(App authorization) `kso.dbsheet.readwrite`Manage Multidimensional Spreadsheets(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |
| dashboard\_id | `integer` | Yes | Dashboard ID | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| name | `string` | Yes | New Dashboard Name |

## Request Body Example

```
{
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
| msg | `string` | Human-readable text information that might be returned in different languages or regions. |

## Response Body Example

```
{
  "data": {
    "dashboard": {
      "data\_source\_ids": [
        0
      ],
      "description": "string",
      "icon": "string",
      "id": 0,
      "name": "string",
      "sheet\_type": "string"
    }
  },
  "code": 0,
  "msg": "string"
}

```
