原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/get-file-path

# Get File Path

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/path](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/path) |
| **HTTP Method** | `GET` |
| **API Description** | Get File Path |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Strategy** | None |
| **Permission Requirements** | Query and Manage Files(App authorization) `kso.file.readwrite`Query File(App authorization) `kso.file.read`Query and Manage Files(User Authorization) `kso.file.readwrite`Query File(User Authorization) `kso.file.read` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | File Path Information |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information according to different languages or regions. |

## Response Body Example

```
{
  "data": {
    "location\_id": "string",
    "location\_type": "link",
    "paths": [
      {
        "file\_id": "string",
        "name": "string"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
