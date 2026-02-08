原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/parent/list-child

# Query Sub Record List

**Label**:`Multi-dimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/parents/{parent\_id}/children](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/parents/%7Bparent_id%7D/children) |
| **HTTP Method** | `GET` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Multi-dimensional Tables(App authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Tables(App authorization) `kso.dbsheet.read`Manage Multi-dimensional Tables(User Authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Tables(User Authorization) `kso.dbsheet.read` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | FilesID | - |
| sheet\_id | `integer` | Yes | Data TableID | - |
| parent\_id | `string` | Yes | Parent RecordID | - |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| page\_size | `integer` | No | Page Size for Paginated Records. Default Value100, Value Range1-1000. | - |
| page\_token | `string` | No | Pagination Start Position. When Pagination Exists, And Not All Pages or maxRecords Records Are Queried, Return Value Includes next\_page\_token | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Vary by Language or Region. |

## Response Example

```
{
  "data": {
    "children": [
      {
        "child\_count": 0,
        "id": "string"
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
