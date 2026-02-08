原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file

# Request File Upload Information

Uploading a File Consists of Three Steps:
📌 **1Use[Request File Upload Information](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file)Interface, Get Information Required to Upload File**
2Build using the upload information from the interface response body. HTTP Request, Upload Physical File to Cloud Storage
3Use[File Upload Completed](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/complete-upload-file)Interface, Submit Upload Completion Information

**Label**Please provide the content you need translated.`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/request\_upload](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bparent_id%7D/request_upload) |
| **HTTP Method** | `POST` |
| **Interface Description** | This is the first step of the three-step upload1Steps, Three-Step Upload Process(Must Succeed to Complete Upload): 1.Request file upload information to obtain upload address and other details.  2.According to the1Return the uploaded information to upload the physical file to cloud storage.  3.Invoke[File Upload Completed]Interface |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Strategy** | None |
| **Permission Request** | Query and Manage Files(App authorization) `kso.file.readwrite`Query and Manage Files(User Authorization) `kso.file.readwrite` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| parent\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`
<OpenapiRenderTable dataSource='[{"key":"file\_id","name":"file\_id","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"

Specify File When Uploadingid

\n","children":[]},{"key":"hashes","name":"hashes","deprecated":false,"type":"array[object]","required":"No","enum":[],"xEnum":[],"description":"File Hash Information, Used for Integrity Check,Mandatory for Public Network,At leastmd5andsha256One of them is not supported by the public network.s2s

\n","children":[{"key":"hashes.items.sum","name":"sum","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Hash Result

\n","children":[]},{"key":"hashes.items.type","name":"type","deprecated":false,"type":"string","required":"Yes","enum":["sha256","md5","sha1","s2s"],"xEnum":["sha256","md5","sha1","s2s"],"description":"Hash Type

\n","children":[]}]},{"key":"internal","name":"internal","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Return intranet upload address or not, default isfalse。(Please prioritize using the intranet for internal service support transmission.)

\n","children":[]},{"key":"name","name":"name","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"File Name(Ignore When Updating File),Need to include file name suffix, e.g., file1.doc

\n","children":[]},{"key":"on\_name\_conflict","name":"on\_name\_conflict","deprecated":false,"type":"string","required":"No","enum":["fail","rename","overwrite","replace"],"xEnum":["fail","rename","overwrite","replace"],"description":"File Name Conflict Resolution Method During Creation(Currently Only Public Network Supportedrenameandoverwrite), Default Not Delivered Asrename

\n","children":[]},{"key":"parent\_path","name":"parent\_path","deprecated":false,"type":"array[string]","required":"No","enum":[],"xEnum":[],"description":"This parameter is used to specify a relative path with respect to the current file directory. Each element in the array represents a path name, not a path.ID.If the specified path does not exist, the system will automatically create it.

\n","children":[]},{"key":"size","name":"size","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"File Size

\n","children":[]},{"key":"storage\_base\_domain","name":"storage\_base\_domain","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"<a href="[http://wps.cn/kdocs.cn/wps365.com(%E5%9B%BD%E9%99%85%E5%8C%96),%E7%AD%BE%E5%8F%91%E7%9A%84%E5%AD%98%E5%82%A8%E7%BD%91%E5%85%B3%E5%9C%B0%E5%9D%80%E4%BC%9A%E6%A0%B9%E6%8D%AEbase\_domain%E4%BC%98%E5%85%88%E5%8C%B9%E9%85%8D">wps.cn/kdocs.cn/wps365.com(Internationalization),The](http://wps.cn/kdocs.cn/wps365.com(%E5%9B%BD%E9%99%85%E5%8C%96),%E7%AD%BE%E5%8F%91%E7%9A%84%E5%AD%98%E5%82%A8%E7%BD%91%E5%85%B3%E5%9C%B0%E5%9D%80%E4%BC%9A%E6%A0%B9%E6%8D%AEbase_domain%E4%BC%98%E5%85%88%E5%8C%B9%E9%85%8D%22%3Ewps.cn/kdocs.cn/wps365.com(Internationalization),The) issued storage gateway address will prioritize matching base\_domain with .wps.cn/.kdocs.cn/.wps365.com first.   
\nIf empty, it will prioritize selecting the associated base\_domain based on the request's host.(Note that some old files are not hosted by storage gateway,Downloading these files may render this parameter ineffective)

\n","children":[]},{"key":"upload\_scene","name":"upload\_scene","deprecated":false,"type":"string","required":"No","enum":["normal\_upload","roaming\_upload"],"xEnum":["normal\_upload","roaming\_upload"],"description":"File Upload Scenario,Default Is’normal\_upload’

\n","children":[]}]' />
## Request Body Example

```
{
  "file\_id": "string",
  "hashes": [
    {
      "sum": "string",
      "type": "sha256"
    }
  ],
  "internal": true,
  "name": "string",
  "on\_name\_conflict": "fail",
  "parent\_path": [
    "string"
  ],
  "size": 0,
  "storage\_base\_domain": "string",
  "upload\_scene": "normal\_upload"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | File Upload Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable text information, may return different text information depending on language or region. |

## Response Body Example

```
{
  "data": {
    "store\_request": {
      "method": "string",
      "url": "string"
    },
    "upload\_id": "string"
  },
  "code": 0,
  "msg": "string"
}

```
