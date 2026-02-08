原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/check-file-exist

# Check if file name already exists

**Label**:`Files`

## Request description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/check\_name](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bparent_id%7D/check_name) |
| **HTTP Method** | `POST` |
| **Interface description** | Check if file name already exists (used for checking duplicate names before upload, copy, move operations) |
| **Signature method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate limit strategy** | None |
| **Permission requirements** | None |

## Path parameters (Path)

| Property name | Type | Required | Description | Optional values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| parent\_id | `string` | Yes |  | - |

## Request body(Body)

**Request body format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| name | `string` | Yes | File name to be checked |

## Request body example

```
{
  "name": "string"
}

```

## Response body(Response)

**HTTPStatus code:** `200`  

**Response body format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Check file name response |
| code | `integer` | - |
| msg | `string` | Human-readable text message, may return different text information depending on language or region. |

## Response body example

```
{
  "data": {
    "is\_exist": true
  },
  "code": 0,
  "msg": "string"
}

```
