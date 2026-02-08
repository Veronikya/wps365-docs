原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/batch-delete-fail-permissions

# Batch Remove Authorization (Single File)

**Label**:`File permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/permissions/batch\_delete](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/permissions/batch_delete) |
| **HTTP Method** | `POST` |
| **Interface Description** | Remove Authorization for a Batch of Subjects |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idIndicates Diskid, Refer todrive.v7\_list\_drivesInterface Returndata.items[?].id | - |
| file\_id | `string` | Yes | file\_idIndicates Fileid,Referencedrive.v7\_list\_filesInterface Returndata.items[?].id, Supports Passing0, Indicates Root Directory of Disk | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| items | `array[object]` | Yes | Authorization Information to be Deleted. Note: If deletion parameters aresubject,subject\_attrcan be omitted. |
| overwrite | `boolean` | No | Whether to Overwrite Sub-Files |

## Request Body Example

```
{
  "items": [
    {
      "subject": {
        "member\_tag": "string",
        "subject\_id": "string",
        "subject\_type": "company"
      }
    }
  ],
  "overwrite": true
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-Readable Text Information, May Return Different Text Information Depending on Language or Region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
