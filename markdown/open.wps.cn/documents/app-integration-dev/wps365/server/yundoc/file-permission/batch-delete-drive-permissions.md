原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/batch-delete-drive-permissions

# Batch Remove Disk Authorization

**Label**:`Files-Permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/permissions/batch\_delete](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/permissions/batch_delete) |
| **HTTP Method** | `POST` |
| **Interface Description** | Applicable to Public Cloud, Remove Authorization for a Batch of Disks |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idIndicates Diskid, Referencedrive.v7\_list\_drivesInterface Returnsdata.items[?].id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| overwrite | `boolean` | No | Whether to Override Sub-files |
| subjects | `array[object]` | Yes | Authorization Information to be Deleted, Limit200Items. Note: If the deletion parameter issubject,subject\_attrOptional. |

## Request Body Example

```
{
  "overwrite": true,
  "subjects": [
    {
      "member\_tag": "string",
      "subject\_id": "string",
      "subject\_type": "company"
    }
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Return Different Text Information Depending on Language or Region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
