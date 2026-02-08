原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/get-file-info

# Get File Information

**Label**Please provide the text that needs to be translated so I can assist you with the translation.`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/files/{file\_id}/meta](https://openapi.wps.cn/v7/files/%7Bfile_id%7D/meta) |
| **HTTP Method** | `GET` |
| **Interface Description** | According tofile\_idGet File Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permissions Request** | Search and Manage Files(App authorization) `kso.file.readwrite`Search File(App authorization) `kso.file.read`Search and Manage Files(User Authorization) `kso.file.readwrite`Search File(User Authorization) `kso.file.read` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes |  | - |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| with\_permission | `boolean` | No | Return File Operation Permission? | - |
| with\_ext\_attrs | `boolean` | No | Return File Extension Attributes? | - |
| with\_drive | `boolean` | No | Return to the file owner?driveInformation | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`
<OpenapiRenderTable hideHeaderKeys='required' dataSource='[{"key":"data","name":"data","deprecated":false,"type":"object","required":"Yes","enum":[],"xEnum":[],"description":"-","children":[{"key":"data.created\_by","name":"created\_by","deprecated":false,"type":"object","required":"Yes","enum":[],"xEnum":[],"description":"

File Creator Information; In a fallback scenario, created\_byoftypeThe field will returnunknown. If the business side uses ittypeField, Need totypeAsunknownProcess Downgrade.

\n","children":[{"key":"data.created\_by.avatar","name":"avatar","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"User or App Avatar

\n","children":[]},{"key":"data.created\_by.company\_id","name":"company\_id","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"The Company To Which The Identity Belongs

\n","children":[]},{"key":"data.created\_by.id","name":"id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"IdentityID

\n","children":[]},{"key":"data.created\_by.name","name":"name","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"User or Application Name

\n","children":[]},{"key":"data.created\_by.type","name":"type","deprecated":false,"type":"string","required":"Yes","enum":["user","sp","unknown"],"xEnum":["user","sp","unknown"],"description":"Identity Type

\n","children":[]}]},{"key":"data.ctime","name":"ctime","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"File Creation Time, Timestamp, Unit in Seconds

\n","children":[]},{"key":"data.drive","name":"drive","deprecated":false,"type":"object","required":"No","enum":[],"xEnum":[],"description":"Drive Details, Default Does Not Return, Include in Parameterswith\_driveParameters Can Be Controlled

\n","children":[{"key":"data.drive.allotee\_id","name":"allotee\_id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Disk Ownership Identityid

\n","children":[]},{"key":"data.drive.allotee\_type","name":"allotee\_type","deprecated":false,"type":"string","required":"Yes","enum":["user","group","app"],"xEnum":["user","group","app"],"description":"Disk Ownership Type

\n","children":[]},{"key":"data.drive.company\_id","name":"company\_id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Enterpriseid

\n","children":[]},{"key":"data.drive.created\_by","name":"created\_by","deprecated":false,"type":"object","required":"Yes","enum":[],"xEnum":[],"description":"X; In a fallback scenario, created\_byoftypeThe field will returnunknown. If the business side uses ittypeField, Need totypeAsunknownProcess Downgrade.

\n","children":[{"key":"data.drive.created\_by.avatar","name":"avatar","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"User or App Avatar

\n","children":[]},{"key":"data.drive.created\_by.company\_id","name":"company\_id","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"The Company To Which The Identity Belongs

\n","children":[]},{"key":"data.drive.created\_by.id","name":"id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"IdentityID

\n","children":[]},{"key":"data.drive.created\_by.name","name":"name","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"User or Application Name

\n","children":[]},{"key":"data.drive.created\_by.type","name":"type","deprecated":false,"type":"string","required":"Yes","enum":["user","sp","unknown"],"xEnum":["user","sp","unknown"],"description":"Identity Type

\n","children":[]}]},{"key":"data.drive.ctime","name":"ctime","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"Creation Time, Timestamp, Unit: Seconds

\n","children":[]},{"key":"data.drive.description","name":"description","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Drive Description

\n","children":[]},{"key":"data.drive.ext\_attrs","name":"ext\_attrs","deprecated":false,"type":"array[object]","required":"No","enum":[],"xEnum":[],"description":"Disk Expansion Attributes

\n","children":[{"key":"data.drive.ext\_attrs.items.name","name":"name","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Property Name

\n","children":[]},{"key":"data.drive.ext\_attrs.items.value","name":"value","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Attribute Value

\n","children":[]}]},{"key":"data.drive.id","name":"id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Driver Diskid

\n","children":[]},{"key":"data.drive.mtime","name":"mtime","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"Modified Time, Timestamp, Unit: Seconds

\n","children":[]},{"key":"data.drive.name","name":"name","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Drive Name

\n","children":[]},{"key":"data.drive.quota","name":"quota","deprecated":false,"type":"object","required":"Yes","enum":[],"xEnum":[],"description":"Disk Capacity

\n","children":[{"key":"data.drive.quota.deleted","name":"deleted","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"The total space occupied by the files in the Recycle Bin, in bytes. Read-only.

\n","children":[]},{"key":"data.drive.quota.remaining","name":"remaining","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"Total remaining space, in bytes. Read-only.

\n","children":[]},{"key":"data.drive.quota.total","name":"total","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"Total allowed storage space, in bytes. Read-only.

\n","children":[]},{"key":"data.drive.quota.used","name":"used","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"Total space used, in bytes. Read-only.

\n","children":[]}]},{"key":"data.drive.source","name":"source","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Disk Source

\n","children":[]},{"key":"data.drive.status","name":"status","deprecated":false,"type":"string","required":"Yes","enum":["inuse","deleted"],"xEnum":["normal","deleted"],"description":"Disk Status

\n","children":[]}]},{"key":"data.drive\_id","name":"drive\_id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Driver Diskid

\n","children":[]},{"key":"data.ext\_attrs","name":"ext\_attrs","deprecated":false,"type":"array[object]","required":"No","enum":[],"xEnum":[],"description":"File Extended Attributes

\n","children":[{"key":"data.ext\_attrs.items.name","name":"name","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Property Name

\n","children":[]},{"key":"data.ext\_attrs.items.value","name":"value","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Attribute Value

\n","children":[]}]},{"key":"data.id","name":"id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Filesid

\n","children":[]},{"key":"data.link\_id","name":"link\_id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Shareid

\n","children":[]},{"key":"data.link\_url","name":"link\_url","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Sharing Linkurl

\n","children":[]},{"key":"data.modified\_by","name":"modified\_by","deprecated":false,"type":"object","required":"Yes","enum":[],"xEnum":[],"description":"File Modifier Information; In a fallback scenario, modified\_byoftypeThe field will returnunknown. If the business side uses ittypeField, Need totypeAsunknownProcess Downgrade.

\n","children":[{"key":"data.modified\_by.avatar","name":"avatar","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"User or App Avatar

\n","children":[]},{"key":"data.modified\_by.company\_id","name":"company\_id","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"The Company To Which The Identity Belongs

\n","children":[]},{"key":"data.modified\_by.id","name":"id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"IdentityID

\n","children":[]},{"key":"data.modified\_by.name","name":"name","deprecated":false,"type":"string","required":"No","enum":[],"xEnum":[],"description":"User or Application Name

\n","children":[]},{"key":"data.modified\_by.type","name":"type","deprecated":false,"type":"string","required":"Yes","enum":["user","sp","unknown"],"xEnum":["user","sp","unknown"],"description":"Identity Type

\n","children":[]}]},{"key":"data.mtime","name":"mtime","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"File Modification Time, timestamp, in seconds

\n","children":[]},{"key":"data.name","name":"name","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"File Name

\n","children":[]},{"key":"data.parent\_id","name":"parent\_id","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Parent Directoryid

\n","children":[]},{"key":"data.permission","name":"permission","deprecated":false,"type":"object","required":"No","enum":[],"xEnum":[],"description":"File Permissions, not returned by default, included in inputwith\_permissionParameters Can Be Controlled

\n","children":[{"key":"data.permission.comment","name":"comment","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Comment

\n","children":[]},{"key":"data.permission.copy","name":"copy","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Copy

\n","children":[]},{"key":"data.permission.copy\_content","name":"copy\_content","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Copy Content

\n","children":[]},{"key":"data.permission.delete","name":"delete","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Delete File

\n","children":[]},{"key":"data.permission.download","name":"download","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Download

\n","children":[]},{"key":"data.permission.history","name":"history","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"History Version, supported only on public network

\n","children":[]},{"key":"data.permission.list","name":"list","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"List

\n","children":[]},{"key":"data.permission.move","name":"move","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Move File

\n","children":[]},{"key":"data.permission.new\_empty","name":"new\_empty","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"New

\n","children":[]},{"key":"data.permission.perm\_ctl","name":"perm\_ctl","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Permission management

\n","children":[]},{"key":"data.permission.preview","name":"preview","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Preview

\n","children":[]},{"key":"data.permission.print","name":"print","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Print

\n","children":[]},{"key":"data.permission.rename","name":"rename","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Rename File

\n","children":[]},{"key":"data.permission.saveas","name":"saveas","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Save As, supported only on public network

\n","children":[]},{"key":"data.permission.secret","name":"secret","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Secure Document, supported only on public network

\n","children":[]},{"key":"data.permission.share","name":"share","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Share

\n","children":[]},{"key":"data.permission.update","name":"update","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Edit/Update

\n","children":[]},{"key":"data.permission.upload","name":"upload","deprecated":false,"type":"boolean","required":"No","enum":[],"xEnum":[],"description":"Upload: Manually Upload New Version

\n","children":[]}]},{"key":"data.shared","name":"shared","deprecated":false,"type":"boolean","required":"Yes","enum":[],"xEnum":[],"description":"Whether to Enable Sharing, Whenlink.status = &apos;open’,sharedAstrue, Other Results Arefalse. If the Caller Wants to Know in Advance Whether the Document Is Shared but Doesn't Want to Call Sharing Information Extra, This Field Can Be Used

\n","children":[]},{"key":"data.size","name":"size","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"File Size

\n","children":[]},{"key":"data.type","name":"type","deprecated":false,"type":"string","required":"Yes","enum":["folder","file","shortcut"],"xEnum":["folder","file","shortcut"],"description":"File Type

\n","children":[]},{"key":"data.version","name":"version","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"File Version

\n","children":[]}]},{"key":"code","name":"code","deprecated":false,"type":"integer","required":"Yes","enum":[],"xEnum":[],"description":"-","children":[]},{"key":"msg","name":"msg","deprecated":false,"type":"string","required":"Yes","enum":[],"xEnum":[],"description":"Readable Text Information, May Return Different Text Information According to Different Languages or Regions.

\n","children":[]}]' />
## Response Body Example

```
{
  "data": {
    "created\_by": {
      "avatar": "string",
      "company\_id": "string",
      "id": "string",
      "name": "string",
      "type": "user"
    },
    "ctime": 0,
    "drive": {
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
    "drive\_id": "string",
    "ext\_attrs": [
      {
        "name": "string",
        "value": "string"
      }
    ],
    "id": "string",
    "link\_id": "string",
    "link\_url": "string",
    "modified\_by": {
      "avatar": "string",
      "company\_id": "string",
      "id": "string",
      "name": "string",
      "type": "user"
    },
    "mtime": 0,
    "name": "string",
    "parent\_id": "string",
    "permission": {
      "comment": true,
      "copy": true,
      "copy\_content": true,
      "delete": true,
      "download": true,
      "history": true,
      "list": true,
      "move": true,
      "new\_empty": true,
      "perm\_ctl": true,
      "preview": true,
      "print": true,
      "rename": true,
      "saveas": true,
      "secret": true,
      "share": true,
      "update": true,
      "upload": true
    },
    "shared": true,
    "size": 0,
    "type": "folder",
    "version": 0
  },
  "code": 0,
  "msg": "string"
}

```
