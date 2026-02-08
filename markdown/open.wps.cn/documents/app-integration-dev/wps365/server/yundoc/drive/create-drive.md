原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/drive/create-drive

# Create Drive Disk

**Label**:`Drive Disk`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | <https://openapi.wps.cn/v7/drives/create> |
| **HTTP Method** | `POST` |
| **Interface Description** | Create Drive Disk |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Drive Disk(App authorization) `kso.drive.readwrite`Manage Drive Disk(User Authorization) `kso.drive.readwrite` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| allotee\_id | `string` | No | Disk Ownership Identityid,Whenallotee\_typeAsuserWhen, this parameter can only be passed by the operatorid(For public network, this can be omitted and defaults to the current operatorid)Or it can be omitted and default to the operator.id; Whenallotee\_typeAsgroupWhen, pass ingroup\_id; Whenallotee\_typeAsappWhen, only pass in the application's operationspid(For public network, this can be omitted and defaults to the current applicationspid)，spidPlease refer to: [Get Current Service Principal Information for Applications](/documents/app-integration-dev/wps365/server/app/get-sp) |
| allotee\_type | `string` | Yes | Disk Ownership Identity Type, Disk Ownership Identity Type:user-Create operator's own private disk,group-Mount drive disk under user group, app-Created Application Disk枚举值：usergroupapp |
| description | `string` | No | - |
| ext\_attrs | `array[object]` | No | Disk Extended Attributes |
| name | `string` | Yes | Drive Disk Name |
| source | `string` | No | Disk Source, default is "yundoc", when allotee\_type is user, this must be specified. 
Public Network: special (My Cloud Documents), tmp (My Roaming Box), secret (Private Folder), feature (Signature Team)
Private Network: private (My Cloud Documents), roaming (My Roaming Box) |
| total\_quota | `integer` | No | Disk Space Quota |

## Request Body Example

```
{
  "allotee\_id": "string",
  "allotee\_type": "user",
  "description": "string",
  "ext\_attrs": [
    {
      "name": "string",
      "value": "string"
    }
  ],
  "name": "string",
  "source": "string",
  "total\_quota": 0
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | File Storage Medium |
| code | `integer` | - |
| msg | `string` | The readable text information may return different text information depending on the language or region. |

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
