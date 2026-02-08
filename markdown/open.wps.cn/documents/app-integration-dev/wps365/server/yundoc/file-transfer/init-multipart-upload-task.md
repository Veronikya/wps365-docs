原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-transfer/init-multipart-upload-task

# Initialize Chunk Upload Task

**Label**Please provide the content to be translated.`Files-Upload/Download`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/create\_multipart\_upload\_task](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bparent_id%7D/create_multipart_upload_task) |
| **HTTP Method** | `POST` |
| **Interface Description** | Chunk Upload Steps: 1.Initialize Chunk Upload Task  2.Issue Chunk Upload Address for Block Upload(Private network required, public network not required, public network step 1 has already obtained the upload address. For details, refer to[Initialize Chunk Upload Task]Response Body Description) 3.Upload Chunked Entity  4.Invoke[File Upload Completed]Interface,Note that completing the submission is not the same interface as bulk upload." |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permissions Required** | Search and Manage Files(App authorization) `kso.file.readwrite`Application Identity Management Document(App authorization) `kso.appfile.readwrite`Search and Manage Files(User Authorization) `kso.file.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | Driver Diskid | - |
| parent\_id | `string` | Yes | FolderidAt Root Directory0) | - |

## Request Body(Body)

**Request Body Format** `application/json`
<OpenapiRenderTable dataSource='[{"key":"delegate\_user\_id","name":"delegate\_user\_id","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"

Application identity can be obtaineddelegate\_user\_idThe parameters delegate users to upload file entities. File operation permissions are still judged based on the operator, but verification is required when uploading entities.delegate\_user\_idyour authentication credentials. After submitting the file upload, The creator of the file remains the operator. This parameter is only allowed when the operator is the application identity.

\n","children":[]},{"key":"display\_size","name":"display\_size","deprecated":false,"type":"integer","required":"No","enum":[],"xEnum":[],"description":"The displayed file size must not be smaller than the actual size of the file. It is used for calculating file space usage, displaying file information, and sorting files by size., If the field is empty, use the actual file size.

\n","children":[]},{"key":"file\_id","name":"file\_id","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"Specify File When Uploadingid

\n","children":[]},{"key":"hashes","name":"hashes","deprecated":false,"type":"array[object]","required":"No","enum":[],"xEnum":[],"description":"File hash information used to set the object key and integrity check; Public network sha256 must be transmitted, other hash values are optionally transmitted, public network does not support s2s

\n","children":[{"key":"hashes.items.sum","name":"sum","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Hash Result

\n","children":[]},{"key":"hashes.items.type","name":"type","deprecated":false,"type":"string","required":"Yes","enum":["sha256","md5","sha1","s2s"],"xEnum":["sha256","md5","sha1","s2s"],"description":"Hash Type

\n","children":[]}]},{"key":"internal","name":"internal","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Return Intranet Upload Address By Defaultfalse。(For Internal Service, Please Prefer Intranet Transfer)

\n","children":[]},{"key":"mode","name":"mode","deprecated":false,"type":"string","required":"No","enum":["sequential","parallel"],"xEnum":["sequential","parallel"],"description":"Upload mode, divided into sequential mode and concurrent disordered mode. Sequential mode requires that all blocks be uploaded in order, concurrent or disordered will cause an error; concurrent disordered mode allows disordered and concurrent uploads, but upload request headers must carry the block&apos;s parallel\_hash information. Public network must transmit but currently only supports sequential, privatization does not have this parameter.

\n","children":[]},{"key":"name","name":"name","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"File Name(Ignore when updating file)

\n","children":[]},{"key":"on\_name\_conflict","name":"on\_name\_conflict","deprecated":false,"type":"string","required":"No","enum":["fail","rename","overwrite","replace"],"xEnum":["fail","rename","overwrite","replace"],"description":"Conflict handling method for file name when creating new(Currently only supported by public networkrenameandoverwrite), Default not to pass isrename

\n","children":[]},{"key":"parent\_path","name":"parent\_path","deprecated":false,"type":"array[string]","required":"No","enum":[],"xEnum":[],"description":"This parameter is used to specify the relative path relative to the current file directory. Each element in the array represents a path name, not a path.IDIf the specified path does not exist, the system will automatically create the path.

\n","children":[]},{"key":"size","name":"size","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"The actual size of the file body

\n","children":[]},{"key":"storage\_base\_domain","name":"storage\_base\_domain","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"<a href="[http://wps.cn/kdocs.cn/wps365.com(%E5%9B%BD%E9%99%85%E5%8C%96),%E7%AD%BE%E5%8F%91%E7%9A%84%E5%AD%98%E5%82%A8%E7%BD%91%E5%85%B3%E5%9C%B0%E5%9D%80%E4%BC%9A%E6%A0%B9%E6%8D%AEbase\_domain%E4%BC%98%E5%85%88%E5%8C%B9%E9%85%8D">wps.cn/kdocs.cn/wps365.com(Internationalization),The](http://wps.cn/kdocs.cn/wps365.com(%E5%9B%BD%E9%99%85%E5%8C%96),%E7%AD%BE%E5%8F%91%E7%9A%84%E5%AD%98%E5%82%A8%E7%BD%91%E5%85%B3%E5%9C%B0%E5%9D%80%E4%BC%9A%E6%A0%B9%E6%8D%AEbase_domain%E4%BC%98%E5%85%88%E5%8C%B9%E9%85%8D%22%3Ewps.cn/kdocs.cn/wps365.com(Internationalization),The) issued storage gateway address will prioritize matching the base\_domain *.wps.cn/*.kdocs.cn/\*.wps365.com.  
\nIf empty, it will prioritize choosing the associated base\_domain based on the request's host.(Note that some old files are not hosted by the storage gateway,This parameter may be invalid for downloading these files)

\n","children":[]},{"key":"upload\_scene","name":"upload\_scene","deprecated":false,"type":"string","required":"No","enum":["normal\_upload","roaming\_upload"],"xEnum":["normal\_upload","roaming\_upload"],"description":"File upload scenario,The default is’normal\_upload’

\n","children":[]}]' />
## Request Body Example

```
{
  "delegate\_user\_id": "string",
  "display\_size": 0,
  "file\_id": "string",
  "hashes": [
    {
      "sum": "string",
      "type": "sha256"
    }
  ],
  "internal": true,
  "mode": "sequential",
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

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Initialize Chunk Upload Task Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable text information, may return different text information based on various languages or regions. |

## Example Of Response Body

```
{
  "data": {
    "part\_count": 0,
    "part\_size": 0,
    "upload\_addr": "string",
    "upload\_id": "string"
  },
  "code": 0,
  "msg": "string"
}

```
