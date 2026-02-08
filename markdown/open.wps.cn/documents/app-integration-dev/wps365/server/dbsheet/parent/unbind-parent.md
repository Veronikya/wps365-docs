原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/parent/unbind-parent

# Unlink Parent-Child Relationship of Record

**Label**:`Multidimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/parents/{parent\_id}/children/batch\_unbind](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/parents/%7Bparent_id%7D/children/batch_unbind) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage Multidimensional Tables(App authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | FilesID | - |
| sheet\_id | `integer` | Yes | Data TableID | - |
| parent\_id | `string` | Yes | Parent RecordID | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| child\_ids | `array[string]` | Yes | Child RecordIDArray |

## Request Body Example

```
{
  "child\_ids": [
    "string"
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, which may return different text information depending on language or region. |

## Response Body Example

```
{
  "data": {
    "child\_ids": [
      "string"
    ],
    "parent\_id": "string"
  },
  "code": 0,
  "msg": "string"
}

```
