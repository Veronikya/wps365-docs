原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/summary

# Overview of Authentication and Authorization

To Enhance API Invocation SecurityWPS The open platform has designed access tokensaccess\_tokenMechanism, Call API When obtaining application resources, you need to go through access\_token Authenticate the caller's identity, that is, notify WPS Who is currently obtaining data for which tenant and in what capacity?

Access credentials are connected. WPS The key to the open platform binds all data access and interface call permissions obtained by the application together, allowing the application to perform read and write operations on resources. Developers are advised to WPS Have a thorough understanding of the access credential mechanism.

WPS Collaboration Open Platform Access Credentials Are Divided Into 2 Class:

* User authorization credentials: User authorizes the application to perform the corresponding operation, such as invoking API Create an AirPage or a Calendar. Call API The data range you can operate on is limited by your own permissions.
* Application Authorization Credentials: The tenant authorizes the application to perform corresponding operations, such as retrieving information about a contact list user. Invoke API The range of operations on data is limited by the data permissions of the application.

## Select Appropriate Access Credentials

Different access credentials represent different resource access permissions, calling the same apiUsing different credentials will retrieve different data.

If your business logic does not require operating on user data resources and only needs to manage resources owned by the application itself, such as creating cloud documents within the application's own document directory space, it is recommended to use application authorization. access\_tokenNo additional authorization required.

If your business logic requires manipulating user data resources, such as creating cloud documents in the user's document directory space, it is recommended to use the user. access\_tokenNo additional authorization required.
In this case, if using app authorization access\_token, you must additionally add corresponding authorization at the resource level for the app. For example, if using app authorization access\_token to access the contacts, you need to configure the app's contact permission range on the developer's permission management page; when using user authorization access\_token you don't need to configure the contact permission range separately but follow access\_token the contact permission range of the associated user.

## How to obtain access tokens

Different API may support one or more types of access tokens as API authentication methods when calling. On the open platform API Request Parameters section of the documentation, you can find the API types of access tokens supported.
Obtaining different access tokens requires different authorization processes:[User authorization process](/documents/app-integration-dev/wps365/server/certification-authorization/user-authorization/flow).[Third-party enterprise app authorization process](/documents/app-integration-dev/wps365/server/certification-authorization/app-authorization/isv-authorization-flow)
