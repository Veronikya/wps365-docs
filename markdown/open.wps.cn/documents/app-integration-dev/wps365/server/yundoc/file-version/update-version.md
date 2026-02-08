原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-version/update-version

# Update File Version Information

Update File Version Information

**Label**Please provide the text you want translated, and I will assist you based on the specified guidelines.`Document Version`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/versions/{version\_num}/update](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/versions/%7Bversion_num%7D/update) |
| **HTTP Method** | `POST` |
| **Interface Description** | Update File Version Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Request** | View and Manage Document Versions(App authorization) `kso.file_version.readwrite`View and Manage Document Versions(User Authorization) `kso.file_version.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |
| version\_num | `integer` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| comment | `string` | No | Version Notes |
| ext\_attrs | `array[object]` | No | Version Extension Attributes |

## Request Body Example

```
{
  "comment": "string",
  "ext\_attrs": [
    {
      "name": "string",
      "value": "string"
    }
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Version History |
| code | `integer` | - |
| msg | `string` | Human-readable text information may return different text information according to different languages or regions. |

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
