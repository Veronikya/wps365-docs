原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/dashboards/list-dashboard

# List Dashboard

**Label**;`OLAP Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/dashboards](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/dashboards) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage OLAP Tables(App authorization) `kso.dbsheet.readwrite`Query OLAP Tables(App authorization) `kso.dbsheet.read`Manage OLAP Tables(User Authorization) `kso.dbsheet.readwrite`Query OLAP Tables(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information according to different languages or regions. |

## Response Example

```
{
  "data": {
    "dashboards": [
      {
        "data\_source\_ids": [
          0
        ],
        "description": "string",
        "icon": "string",
        "id": 0,
        "name": "string",
        "sheet\_type": "string"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
