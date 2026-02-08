原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/recycle-bin-management/list-files

# Get Recycle Bin File List

Get Recycle Bin File List

**Label**:`Files` `Recycle bin`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/deleted_files> |
| **HTTP Method** | `GET` |
| **API Description** | Get Recycle Bin File List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query Recycle Bin(App authorization) `kso.deleted_file.read`Query Recycle Bin(User Authorization) `kso.deleted_file.read` |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | No |  | - |
| with\_ext\_attrs | `boolean` | No | Get Extended Attributes | - |
| page\_size | `integer` | Yes | Page Size | - |
| page\_token | `string` | No | Paginationtoken | - |
| with\_drive | `boolean` | No | Whether to GetdriveInformation | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| No dataNo data |

## Response body example

```
{
  "data": {
    "items": [
      {
        "created\_by": {
          "avatar": "string",
          "company\_id": "string",
          "id": "string",
          "name": "string",
          "type": "user"
        },
        "ctime": 0,
        "deleted\_by": {
          "avatar": "string",
          "company\_id": "string",
          "id": "string",
          "name": "string",
          "type": "user"
        },
        "drive": {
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
        "drive\_id": "string",
        "dtime": 0,
        "ext\_attrs": [
          {
            "name": "string",
            "value": "string"
          }
        ],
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
        "name": "string",
        "parent\_id": "string",
        "size": 0,
        "type": "folder",
        "version": 0
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
