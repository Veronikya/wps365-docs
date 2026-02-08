原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/get-version-download-url

# Get Specified File Version Download URL

**Label**:`Document Version`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/versions/{version\_num}/download](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/versions/%7Bversion_num%7D/download) |
| **HTTP Method** | `GET` |
| **API Description** | Get Specified File Version Download URL |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Query and Manage Document Version(App authorization) `kso.file_version.readwrite`Query Document Version(App authorization) `kso.file_version.read`Query and Manage Document Version(User Authorization) `kso.file_version.readwrite`Query Document Version(User Authorization) `kso.file_version.read` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Drive Diskid | - |
| file\_id | `string` | Yes | Filesid | - |
| version\_num | `integer` | Yes | File Version | - |

## Query Parameter (Query)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| with\_hash | `boolean` | No | Return Checksum? | - |
| internal | `boolean` | No | Return Internal Download URL? Default isfalse.(If internal service supports internal transfer, please prioritize internal network) | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Get File Download Information Response Body |
| code | `integer` | - |
| msg | `string` | Human Readable Text Information, possibly returning different texts based on language or region. |

## Example of Response Body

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
