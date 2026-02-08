原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/batch-remove-file

# Batch Move File(s))

**Label**Please provide the text that needs to be translated from Simplified Chinese to English (US).`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/batch\_move](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/batch_move) |
| **HTTP Method** | `POST` |
| **Interface Description** | Batch Move Files(Clip) |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Strategy** | None |
| **Permission Request** | Search and Manage Files(App authorization) `kso.file.readwrite`Search and Manage Files(User Authorization) `kso.file.readwrite` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Driver Diskid | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| dst\_drive\_id | `string` | Yes | Target Driveid |
| dst\_parent\_id | `string` | Yes | Target Folderid(When in the root directory)0) |
| file\_ids | `array[string]` | Yes | FilesidList |

## Request Body Example

```
{
  "dst\_drive\_id": "string",
  "dst\_parent\_id": "string",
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
| msg | `string` | Human-readable text information may return different text information based on different languages or regions. |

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
