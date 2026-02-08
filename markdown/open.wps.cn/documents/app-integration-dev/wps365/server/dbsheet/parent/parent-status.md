原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/parent/parent-status

# Check If Parent-Child Relationship Is Disabled (Effective Only on Front-End)

**Label**;`Multidimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/parents/status](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/parents/status) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirement** | Manage Multidimensional Tables(App authorization) `kso.dbsheet.readwrite`Query Multidimensional Tables(App authorization) `kso.dbsheet.read`Manage Multidimensional Tables(User Authorization) `kso.dbsheet.readwrite`Query Multidimensional Tables(User Authorization) `kso.dbsheet.read` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | FilesID | - |
| sheet\_id | `integer` | Yes | Data TableID | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information which may return different text information depending on language or region. |

## Response Body Example

```
{
  "data": {
    "enable": true
  },
  "code": 0,
  "msg": "string"
}

```
