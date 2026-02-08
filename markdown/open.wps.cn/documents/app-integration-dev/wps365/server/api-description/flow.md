原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/flow

# Calling Process

![Calling Process](https://cloudcdn.qwps.cn/open/_img/375423cb81.png "Calling Process")

1Create Application: Developers need to first create an application in the developer backend, selecting the appropriate application type according to their needs.[Understand Application Type](/documents/app-integration-dev/guide/start/app-type)

2, Application API Permission:API The required permissions are marked in the interface document. Developers can find them in the Developer Backend.-Apply at the "Permission Request" section.

3Get Access CredentialsWPS The open platform has set up multiple access credentials (also known as `access_token`), different access credentials signify varying levels of resource access permissions. Call API When requesting, it is necessary to carry access credentials to obtain resource information within the scope of permissions.[Understand Access Credentials](/documents/app-integration-dev/wps365/server/certification-authorization/summary)

4Configure Application Data Permissions: When the application applies for certain parts API After granting permissions (such as contacts), you also need to configure the corresponding data permissions and submit them for review. The permissions take effect only after the review is approved, then you can successfully invoke. API Retrieve Data or Call Otherwise API Permission error may occur. (Third-party enterprise applications do not require developer approval; tenant enterprises set it during application installation.)

5Settings IP whitelist (optional): To enhance application security, you can set IP Whitelist. Only when the source IP is on the whitelist,WPS the open platform will respond, otherwise the request will be rejected.

6Knowing the definitions of common terminology will help you correctly call the interface.[Understand general parameters](/documents/app-integration-dev/wps365/server/api-description/noun-description)

7Understanding the platform's general error codes will assist in identifying calling issues.[Understand common error codes](/documents/app-integration-dev/wps365/server/api-description/errorcode)
