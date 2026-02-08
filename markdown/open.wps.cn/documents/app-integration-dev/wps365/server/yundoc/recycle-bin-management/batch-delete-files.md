原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/recycle-bin-management/batch-delete-files

# Batch Delete Files from Primary Recycle Bin

Batch Delete Files from Primary Recycle Bin, Delete Destination By delete\_type Parameter Settings, Supports Only Next Level second Or permanent

**Label**;`Files` `Recycle bin`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/deleted_files/batch_delete> |
| **HTTP Method** | `POST` |
| **API Description** | Batch Delete Files from Primary Recycle Bin, Delete Destination Bydelete\_typeSettings,Supports Only Next LevelsecondOrpermanent |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage Recycle Bin(App authorization) `kso.deleted_file.readwrite`Query and Manage Recycle Bin(User Authorization) `kso.deleted_file.readwrite` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| delete\_type | `string` | No | Target Location Can Be Specified for Deletion枚举值：firstsecondpermanent |
| file\_ids | `array[string]` | Yes | - |

## Request Body Example

```
{
  "delete\_type": "first",
  "file\_ids": [
    "string"
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Batch Task Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Return Different Text Based on Language or Region. |

## Response Body Example

```
{
  "data": {
    "task\_id": "string"
  },
  "code": 0,
  "msg": "string"
}

```
