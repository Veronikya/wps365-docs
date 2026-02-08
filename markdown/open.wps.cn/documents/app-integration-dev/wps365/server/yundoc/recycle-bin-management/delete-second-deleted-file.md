原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/recycle-bin-management/delete-second-deleted-file

# Secondary Recycle Bin Single File Deletion

Delete File from Final Recycle Bin, Destination by delete\_type Parameter Set, Only Support Specified as Next Level permanent

**Label**.`Files` `Recycle bin`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/second\_deleted\_files/{file\_id}/delete](https://openapi.wps.cn/v7/second_deleted_files/%7Bfile_id%7D/delete) |
| **HTTP Method** | `POST` |
| **Interface Description** | Delete File from Final Recycle Bin, Destination bydelete\_typeSettings,Only Support Specified as Next Levelpermanent |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage Recycle Bin(App authorization) `kso.deleted_file.readwrite`Query and Manage Recycle Bin(User Authorization) `kso.deleted_file.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| delete\_type | `string` | No | Specify Target Location for File Deletion枚举值：firstsecondpermanent |

## Request Body Example

```
{
  "delete\_type": "first"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text information, may return different text information based on languages or regions. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
