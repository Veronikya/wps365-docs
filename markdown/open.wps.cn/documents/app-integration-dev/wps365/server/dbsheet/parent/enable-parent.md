原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/parent/enable-parent

# Enable Parent-Child Relationship (Effective Only on Frontend)

**Label**:`Multidimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/parents/enable](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/parents/enable) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage Multidimensional Tables(App authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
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
| msg | `string` | Human-readable text information that may return different text information in different languages or regions. |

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
