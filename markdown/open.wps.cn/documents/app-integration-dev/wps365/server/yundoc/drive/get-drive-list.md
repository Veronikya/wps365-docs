原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/drive/get-drive-list

# Get Disk List

**Label**:`Drive`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/drives> |
| **HTTP Method** | `GET` |
| **Interface Description** | Get Disk List |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Requirements** | Manage Drive(App authorization) `kso.drive.readwrite`Manage Drive(User Authorization) `kso.drive.readwrite` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| allotee\_type | `string` | Yes | Disk Ownership Identity Type, Disk Ownership Identity Type:user-Get Personal Private Disk List of Operator,group-Get Disk List Under User Group, app-Get Application Disk List Under Application | `user`, `group`, `app` |
| allotee\_id | `string` | No | Disk Ownership Identityid,Whenallotee\_typeAsuser, this parameter can only be passed as the operatorid(Public Network Can Be Omitted, Default to Current Operatorid), or Can Be Omitted and Defaults to Operatorid; whenallotee\_typeAsgroup, when, pass ingroup\_id;Whenallotee\_typeAsappHour,Only Pass in the Application Operatedspid(Public Network Can Be Omitted, Default to Current Operated Applicationspid) | - |
| with\_ext\_attrs | `boolean` | No | Whether to Get Disk Extended Attributes | - |
| page\_size | `integer` | Yes | Page Size,Public Network Limit Maximum is500 | - |
| page\_token | `string` | No | Paginationtoken | - |
| sources | `array` | No | Disk Source, whenallotee\_typeAsuser, this parameter can currently be multi-selected  Public Network:special(My Cloud Docs),tmp(My Roaming Box),secret(Private Folder),feature(Signature Team) Private Network:private(My Cloud Docs),roaming(My Roaming Box) | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | File Storage Medium |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text depending on language or region. |

## Response Body Example

```
{
  "data": {
    "items": [
      {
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
      }
    ],
    "next\_page\_token": "string"
  },
  "code": 0,
  "msg": "string"
}

```
