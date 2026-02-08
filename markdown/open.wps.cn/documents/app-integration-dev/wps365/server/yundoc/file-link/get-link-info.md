原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-link/get-link-info

# Get Share Link Information

Get Share Link Information

**Label**Please provide the text elements you would like translated.`@string/public_file`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/links/{link\_id}/meta](https://openapi.wps.cn/v7/links/%7Blink_id%7D/meta) |
| **HTTP Method** | `GET` |
| **Interface Description** | According tolinkIdGet Share Link Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Required** | View and Manage File Sharing(App authorization) `kso.file_link.readwrite`View and Manage File Sharing(User Authorization) `kso.file_link.readwrite` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| link\_id | `string` | Yes |  | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Link Metadata |
| code | `integer` | - |
| msg | `string` | The text information that can be read by humans may return different text information depending on the language or region. |

## Response Body Example

```
{
  "data": {
    "created\_by": {
      "avatar": "string",
      "company\_id": "string",
      "id": "string",
      "name": "string",
      "type": "user"
    },
    "ctime": 0,
    "drive\_id": "string",
    "file\_id": "string",
    "id": "string",
    "mtime": 0,
    "opts": {
      "allow\_perm\_apply": true,
      "check\_code": "string",
      "close\_after\_expire": true,
      "expire\_period": 0,
      "expire\_time": 0
    },
    "role\_id": "string",
    "scope": "anyone",
    "status": "open",
    "url": "string"
  },
  "code": 0,
  "msg": "string"
}

```
