原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-version/get-version

# Get File Version Information

Get File Version Information

**Label**I'm sorry, it seems the text you're asking me to translate is missing. Could you provide the text you'd like translated into English?`Document Version`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/versions/{version\_num}/meta](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/versions/%7Bversion_num%7D/meta) |
| **HTTP Method** | `GET` |
| **Interface Description** | Get File Version Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Request** | Manage and View Document Versions(App authorization) `kso.file_version.readwrite`Check Document Version(App authorization) `kso.file_version.read`Manage and View Document Versions(User Authorization) `kso.file_version.readwrite`Check Document Version(User Authorization) `kso.file_version.read` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Driver Diskid | - |
| file\_id | `string` | Yes | Filesid | - |
| version\_num | `integer` | Yes | File Version | - |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| with\_ext\_attrs | `boolean` | No | Check Version Extended Properties? | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Version History |
| code | `integer` | - |
| msg | `string` | Human-readable text information may return different text information based on different languages or regions. |

## Response Body Example

```
{
  "data": {
    "comment": "string",
    "created\_by": {
      "avatar": "string",
      "company\_id": "string",
      "id": "string",
      "name": "string",
      "type": "user"
    },
    "ctime": 0,
    "ext\_attrs": [
      {
        "name": "string",
        "value": "string"
      }
    ],
    "file\_id": "string",
    "hash": {
      "sum": "string",
      "type": "sha256"
    },
    "id": "string",
    "modified\_by": {
      "avatar": "string",
      "company\_id": "string",
      "id": "string",
      "name": "string",
      "type": "user"
    },
    "mtime": 0,
    "size": 0,
    "version": 0
  },
  "code": 0,
  "msg": "string"
}

```
