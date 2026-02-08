原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/introduce

# Product Introduction

## Overview

WPS365The product serves as a new productivity platform for office environments, comprehensive for one-stopAIoffice scenarios, aiming to help enterprises or organizations improve productivity.WPS365Composed ofWPS Office、WPS AIEnterprise Edition,WPScollaboration suites, including cloud documents, AirPage, messaging and conversations, email, to-do, calendar, meetings,OFFICEclient applications, and other business domains.[Click here to learn moreWPS365](https://365.wps.cn/)

Within enterprises or organizations, besidesWPS 365there are usually otherITsystems such asOA、CRM、ERPvarious industry-specific systems within the organization. These systems, along withWPS365collectively bear the responsibility of digital operation for the organization, and therefore typically need to**integrate, coordinate**to provide employees with a better daily usage experience and further advance digital transformation for the enterprise or organization.

WPS365The application targets these scenarios, with each business domain offering extensive server-sideWPS 365 OpenAPIclient applications,JSAPIcallback events, etc., providing otherITsystems withWPS 365business within.

## common business domains

WPS365has nearly20business domains. Below introduces several typical business domains and their open capabilities.

**Contacts**

refers to the WPS365 account system, with an enterprise address book including departments, users, user groups, etc. On the address book side, WPS365 offers rich management capabilities for querying, creating, deleting, updating, and moving departments/users, enabling synchronization of the WPS365 account system with existing enterprise account systems, single sign-on scenarios, etc. It also provides change events for departments/users, allowing third-party systems to subscribe and monitor WPS365 account status changes.

~Frequently UsedAPIList

| APIName | Description | Permission Request | Request Path |
| --- | --- | --- | --- |
| [Create Department](/documents/app-integration-dev/wps365/server/address-book/dept/create-dept) | Create New Department Under Enterprise | Query and Manage Contacts Information (App Authorization) | [https://openapi.wps.cn/v7/depts/create](/documents/app-integration-dev/wps365/server/address-book/dept/create-dept) |
| [Create User](/documents/app-integration-dev/wps365/server/address-book/user/create-user) | Create New User Under a Specific Department | Query and Manage Contacts Information (App Authorization) | [https://openapi.wps.cn/v7/users/create](/documents/app-integration-dev/wps365/server/address-book/user/create-user) |
| [Add User to Department](/documents/app-integration-dev/wps365/server/address-book/user/join-dept) | Move User to Specific Department | Query and Manage Contacts Information (App Authorization) | [https://openapi.wps.cn/v7/depts/{dept\_id}/members/{user\_id}/create](/documents/app-integration-dev/wps365/server/address-book/user/join-dept) |
| [Query User List Under Department](/documents/app-integration-dev/wps365/server/address-book/user/get-dept-user) | Query All Users' Information Under Specific Department | Query and Manage Contacts Information (App Authorization)Query Contacts Information (App Authorization) | [https://openapi.wps.cn/v7/depts/{dept\_id}/members](/documents/app-integration-dev/wps365/server/address-book/user/get-dept-user) |

[Click Here to See MoreAPI](/documents/app-integration-dev/wps365/server/address-book/company/get-company-info)

**Cloud Documents**

It refers toWPS365Online document management capabilities, cloud documents can be stored in different folders under personal space and team space. Cloud documents offer file (folder) creation management, file upload and download, file sharing, file permission management, and full lifecycle management capabilities. Enterprises can integrate third-party systems with cloud documents, such as automatically saving attachments from the email system to cloud documents orOAuploading files directly from the cloud documents in the system.

~Frequently UsedAPIList

| APIName | Description | Permission Request | Request Path |
| --- | --- | --- | --- |
| [Create Drive](/documents/app-integration-dev/wps365/server/yundoc/drive/create-drive) | Create New Enterprise Team, Team Files are Stored in Drive | Manage Drive (App Authorization)Manage Drive (User Authorization) | [https://openapi.wps.cn/v7/drives/create](/documents/app-integration-dev/wps365/server/yundoc/drive/create-drive) |
| [Create File (Folder)](/documents/app-integration-dev/wps365/server/yundoc/file/create-file) | Create File or Folder Under Specific Drive | Query and Manage Files (App Authorization)Query and Manage Files (User Authorization) | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/create](/documents/app-integration-dev/wps365/server/yundoc/file/create-file) |
| [Retrieve File Download Info](/documents/app-integration-dev/wps365/server/yundoc/file/get-file-download) | Get File Download Link | Query and Manage Files (App Authorization)Query File (App Authorization)Query and Manage Files (User Authorization)Search File (User Authorization) | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/download](/documents/app-integration-dev/wps365/server/yundoc/file/get-file-download) |
| [Request File Upload Information](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file) | The First Step of the Three-Step File Upload Process | Query and Manage Files (App Authorization)Query and Manage Files (User Authorization) | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{parent\_id}/request\_upload](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file) |

[Click Here to See MoreAPI](/documents/app-integration-dev/wps365/server/yundoc/introduce)

**Messages and Conversations**

Based onWPSInstant Messaging Provided by WPS Teams,WPS365Opened capabilities for group chat management, sending messages, querying messages, etc., allowing enterprises to leverage these capabilities to establish more timely and efficient communication channels for various businesses. For example, in a ticketing system, you can connect to the group chat management interface and automatically create relevant group chats based on ticket automation.,WPSCollaboration also provides the capability of bots, which can be used to automatically push messages to users, such as email notifications and department announcements.

~Frequently UsedAPIList

|  |  |  |  |
| --- | --- | --- | --- |
| **APIName** | **Description** | **Permission Request** | **Request Path** |
| [Send messages](/documents/app-integration-dev/wps365/server/im/message/single-create-msg) | Application ApprovedWPSSend Message to User or Session in WPS Teams | Query and Manage Session Messages (App Authorization) | [https://openapi.wps.cn/v7/messages/create](/documents/app-integration-dev/wps365/server/im/message/single-create-msg) |
| [Create Session](/documents/app-integration-dev/wps365/server/im/chat/create-chat) | Create Private Chat or Group Chat Session | Query and Manage Sessions (App Authorization) | [https://openapi.wps.cn/v7/chats/create](/documents/app-integration-dev/wps365/server/im/chat/create-chat) |
| [Bulk Add Team Members](/documents/app-integration-dev/wps365/server/im/chat/batch-get-chat-member) | Add New Member to a Group Chat | Query and Manage Sessions (App Authorization) | [https://openapi.wps.cn/v7/chats/%7Bchat\_id%7D/members/batch\_create](/documents/app-integration-dev/wps365/server/im/chat/batch-get-chat-member) |
| [Create Department Group](/documents/app-integration-dev/wps365/server/im/dept-chat/create-dept-chat) | Create Group Based on Department, Members Automatically Updated According to Department | Read/Write Department Group (App Authorization) | [https://openapi.wps.cn/v7/chats/create\_dept\_chat](/documents/app-integration-dev/wps365/server/im/dept-chat/create-dept-chat) |

[Click Here to See MoreAPI](/documents/app-integration-dev/wps365/server/im/message/message-content-description)

**Workplace**

Based onWPSThe workspace management capabilities provided by Teams allow enterprises to integrate internal systems intoWPSCollaboration Workspace: Use the workspace as an office portal. Employees can open all third-party systems directly within the workspace for more efficient daily work.

**Client**

Based onWPS OfficeClientWPS Provided by WPS Teams ClientJSAPIWith front-end capabilities such asWPS OfficeEmbed Add-ins, or Add Macro Events to Docs, Presentation, Spreadsheet Components.

[Click Here to See MoreAPI](https://open.wps.cn/documents/dynamic.html?link=/app-integration-dev/wps365/client/wpsoffice/wps-integration-mode/wps-client-dev-introduction.html)

## Usage

Approve[Developer Console](https://open.wps.cn/developer/home)Create an app to make API calls using the app identity.WPS365Open Various Interfaces

View detailed usage instructions[Overview of Custom App](https://open.wps.cn/documents/app-integration-dev/guide/self-app/summary.html)
