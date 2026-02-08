原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-version/get-version-list

# Get File Version List

Get File Version List

**Label**Please provide the text you need translated.`Document Version`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/versions](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/versions) |
| **HTTP Method** | `GET` |
| **Interface Description** | Get File Version List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Request** | Manage Document Versions(App authorization) `kso.file_version.readwrite`Check Document Version(App authorization) `kso.file_version.read`Manage Document Versions(User Authorization) `kso.file_version.readwrite`Check Document Version(User Authorization) `kso.file_version.read` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Driver Diskid | - |
| file\_id | `string` | Yes | Filesid | - |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| page\_size | `integer` | Yes | Page Size | - |
| page\_token | `string` | No | Paginationtoken | - |
| with\_comment | `boolean` | No | Check Version Notes | - |
| with\_ext\_attrs | `boolean` | No | Check Version Extension Attributes? | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Version History List |
| code | `integer` | - |
| msg | `string` | Human-readable text information may display differently based on language or region settings. |

## Response Example

```
{
  "data": {
    "items": [
      {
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
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
