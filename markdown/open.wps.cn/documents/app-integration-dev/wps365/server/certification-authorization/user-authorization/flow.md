原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/user-authorization/flow

# User Authorization Process

## Process Description

1The Developer At`Developer Backend-Security Settings`Configure Callback URL.
2When The User Accesses The Application, The App Constructs The Authorization Redirect Link As Required. After Successful Authorization, The Page Will Redirect To The Authorization Callback URL `redirect_uri`With `code` and `state` Parameters. Example:`redirect_uri?code={string}&state={string}`By User
3Via `code` [Get User access\_token](/documents/app-integration-dev/wps365/server/certification-authorization/get-token/get-user-access-token)By User
4Via User access\_token [Get User Information](/documents/app-integration-dev/wps365/server/certification-authorization/user-authorization/user-info)By User

![Call Sequence](https://cloudcdn.qwps.cn/open/_img/f1bc475482.png "Call Sequence")

## Construct Authorization Redirect Link

According To The Definition, Construct Authorization Redirect Link. After The User Agrees To Authorization, It Will Redirect To The Specified `redirect_uri`With `code`And`state` Two Parameters.

**Please Note: Third-party Enterprise Applications Invoking TheWPSApp Market Must Use The App Market's Dedicated Authorization Interface:**[ISVApplication Authorization Interface](https://kdocs.cn/l/ciQyBkr15Rq3)

### Request Description

| **Request URL** | <https://openapi.wps.cn/oauth2/auth> |
| --- | --- |
| **Request Method** | GET |
| **Signature Method** | None |
| **Supported Application Types** | Enterprise Self-built Apps, Third-party Enterprise Apps, Third-party Personal Apps |
| **Permission Requirements** | None |

### Query Parameters (query )

| **Parameter** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| client\_id | string | Yes | Apply APPID |
| response\_type | string | Yes | Parameter Value Must Be `code` |
| redirect\_uri | string | Yes | Configured In The Developer Backend Application [User Authorization Callback URL] AfterencodeValue |
| scope | string | Yes | Comma-separated Permissions, Such As:`scope1,scope2,scope3` |
| state | string | No | Custom Application Data Will Be Passed Out During Authorization Redirection |

### Request URL Example

```
[GET] https://openapi.wps.cn/oauth2/auth?response_type=code&client_id={string}&redirect_uri={string}&scope={scope1,scope2,scope3}&state={string}

```

### Request Response

* If The User Is Not Logged In, They Will First Be Redirected To The Login Page:

![User Sign in](https://cloudcdn.qwps.cn/open/_img/fe3c347bd4.png "User Sign in")

* If The User Is Logged In But Not Authorized, They Will First Be Redirected To The Authorization Page:

![User Authorization](https://cloudcdn.qwps.cn/open/_img/8e1198f143.png "User Authorization")

* If The User Is Already Authorized, They Will Be Redirected To `redirect_uri`And carry\*\*Temporary authorization code `code` And user-defined parameters `state`\*\*Example:`redirect_uri?code={string}&state={string}`By User

📌 **Notice:`code` In exchange access\_token The voucher can only be used once and 10 Minutes expired automatically if not used.**

## According to code Get User access\_token

Application Acquired `code` After that, the server calls the interface to obtain the credential for accessing user authorization. access\_token.See Details[Get User access\_token](/documents/app-integration-dev/wps365/server/certification-authorization/get-token/get-user-access-token)By User

Please note: Due to the application APPKEY and obtained access\_token The security level is relatively high, refresh later. access\_tokenVia access\_token Steps to obtain user information must call the server interface.

## Refresh User access\_token

access\_token Validity period is 2 Developer Can Use refresh\_token Invoke[Refresh User access\_token](/documents/app-integration-dev/wps365/server/certification-authorization/get-token/refresh-user-access-token)Regenerate a valid one access\_tokenNote. 2 Point

* If original access\_token Unexpired, Original access\_token It can still be used until the original expiration date.
* Retrieve access\_token The value and original access\_token **Inconsistent**Please pay attention to the usage

refresh\_token Validity Period: 365 Sky, When refresh\_token After expiration, you need to reauthorize.
Use refresh\_token Refresh access\_token When, a new will be returned. refresh\_token, Original refresh\_token Auto Expiration.
