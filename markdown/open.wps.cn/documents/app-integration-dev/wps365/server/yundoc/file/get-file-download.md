原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/get-file-download

# Get File Download Information

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/download](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/download) |
| **HTTP Method** | `GET` |
| **API Description** | Get file download information, downloads are in original format, no conversion and content merging |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage Files(App authorization) `kso.file.readwrite`Query Files(App authorization) `kso.file.read`Application Identity Management Document(App authorization) `kso.appfile.readwrite`Query and Manage Files(User Authorization) `kso.file.readwrite`Query Files(User Authorization) `kso.file.read` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| with\_hash | `boolean` | No | Return Verification Value,Corresponding Responsehashes | - |
| internal | `boolean` | No | Return Internal Network Download Address, Default isfalse.(Internal services support internal network transmission, prioritize internal use) | - |
| storage\_base\_domain | `string` | No | wps.cn/kdocs.cn/wps365.com(Internationalization),The issued storage gateway address will prioritize matching \*.wps.cn/\*.kdocs.cn/\*.wps365.com based on the base\_domain. If empty, it will prioritize selecting the associated base\_domain based on the requested host.(Note that some old files are not hosted by storage gateway,This parameter may be invalid for downloading these files) | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Get File Download Information Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information in various languages or regions. |

## Response body example

```
{
  "data": {
    "hashes": [
      {
        "sum": "string",
        "type": "sha256"
      }
    ],
    "url": "string"
  },
  "code": 0,
  "msg": "string"
}

```
