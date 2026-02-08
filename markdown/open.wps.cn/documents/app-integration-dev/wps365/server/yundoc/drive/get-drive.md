原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/drive/get-drive

# Get Disk Information

**Label**:`Driver Disk`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/meta](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/meta) |
| **HTTP Method** | `GET` |
| **Interface Description** | Get Disk Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Request** | Manage Drive(App authorization) `kso.drive.readwrite`Manage Drive(User Authorization) `kso.drive.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Selectable Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Selectable Value |
| --- | --- | --- | --- | --- |
| with\_ext\_attrs | `boolean` | No | Get Disk Extended Attributes | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Storage Medium |
| code | `integer` | - |
| msg | `string` | Human-readable text information may be returned in different languages or regions with varying text content. |

## Response Body Example

```
{
  "data": {
    "allotee\_id": "string",
    "allotee\_type": "user",
    "company\_id": "string",
    "created\_by": {
      "avatar": "string",
      "company\_id": "string",
      "id": "string",
      "name": "string",
      "type": "user"
    },
    "ctime": 0,
    "description": "string",
    "ext\_attrs": [
      {
        "name": "string",
        "value": "string"
      }
    ],
    "id": "string",
    "mtime": 0,
    "name": "string",
    "quota": {
      "deleted": 0,
      "remaining": 0,
      "total": 0,
      "used": 0
    },
    "source": "string",
    "status": "inuse"
  },
  "code": 0,
  "msg": "string"
}

```
