原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/batch-download-files

# Batch File Download

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/batch\_download](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/batch_download) |
| **HTTP Method** | `GET` |
| **API Description** | Batch File Download |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirement** | None |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |

## Query Parameter (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_ids | `array` | Yes | FilesidList, upper limit based on user privileges | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`
<OpenapiRenderTable hideHeaderKeys='required' dataSource='[{"key":"data","name":"data","deprecated":false,"type":"object","required":"Yes","enum":[],"xEnum":[],"description":"

Batch Obtain File Download Information Response Body

\n","children":[{"key":"data.url","name":"url","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"["Download address. In a public network environment, when the returned address's top-level domain is a Kingsoft Office managed domain (<a href="[http://wps.cn">wps.cn](http://wps.cn%22%3Ewps.cn) or kdocs.cn), the download address must be called with the same login credentials (wpssid or ksosid) and device information credentials (wpsua or KSO device information collection scheme, which are not required if not provided when calling the address application interface) as when calling this address application interface. The storage gateway will perform verification. For the storage gateway interface, refer to the document: <a href="[https://365.kdocs.cn/l/crbR9EANphse">https://365.kdocs.cn/l/crbR9EANphse](https://365.kdocs.cn/l/crbR9EANphse%22%3Ehttps://365.kdocs.cn/l/crbR9EANphse)

\n"][]}]},{"key":"code","name":"code","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"-","children":[]},{"key":"msg","name":"msg","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"["Human-readable text information may be returned in different languages or regions."]

\n","children":[]}]' />
## Response Body Example

```
{
  "data": {
    "url": "string"
  },
  "code": 0,
  "msg": "string"
}

```
