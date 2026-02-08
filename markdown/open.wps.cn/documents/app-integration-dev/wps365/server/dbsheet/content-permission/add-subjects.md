原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/add-subjects

# Batch Add Members

**Label**;`PivotTable`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions/subjects/batch\_add](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions/subjects/batch_add) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirement** | Manage Multi-dimensional Tables(App authorization) `kso.dbsheet.readwrite`Manage Multi-dimensional Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| cloud\_permission\_id | `integer` | Yes | Permission Group to Authorizeid |
| cloud\_permission\_name | `string` | No | Permission Group Name to Authorize (When File Sharing is Disabled,cloud\_permission\_idAs0this field is needed then) |
| permission\_type | `string` | Yes | Authorized Permission Group Type枚举值：systemteam\_customcontent\_custom |
| subjects | `array[object]` | Yes | Authorized Entities List |

## Request Body Example

```
{
  "cloud\_permission\_id": 0,
  "cloud\_permission\_name": "string",
  "permission\_type": "system",
  "subjects": [
    {
      "company\_id": "string",
      "subject\_avatar": "string",
      "subject\_id": "string",
      "subject\_name": "string",
      "subject\_type": "user"
    }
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
| msg | `string` | Human Readable Text Information, May Return Different Text Information Based on Different Languages or Regions. |

## Response Body Example

```
{
  "data": {
    "failed\_subjects": [
      {
        "err\_code": "string",
        "err\_reason": "string",
        "subject\_id": "string"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
