原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/recycle-bin-management/delete-file

# Delete Primary Recycle Bin Files

Delete Primary Recycle Bin Files

**Label**:`Files` `Recycle bin`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/deleted\_files/{file\_id}/delete](https://openapi.wps.cn/v7/deleted_files/%7Bfile_id%7D/delete) |
| **HTTP Method** | `POST` |
| **Interface Description** | Delete Primary Recycle Bin Files |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Requirement** | Query and Manage Recycle Bin(App authorization) `kso.deleted_file.readwrite`Query and Manage Recycle Bin(User Authorization) `kso.deleted_file.readwrite` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| delete\_type | `string` | No | Specify Target Location for Deleting Files枚举值：firstsecondpermanent |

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
| msg | `string` | Human-readable text that may return different text depending on language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
