原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/app-authorization/isv-authorization-flow

# Third-Party Enterprise Application Authorization Process

Third-party enterprise applications obtain application authorization credentials through the following process. access\_tokenThe translation rules outlined above are not intended for translation. Please provide the text you would like me to translate in the next message.

1, in`Developer Backend-Permission Request`Request the necessary permissions.

2, in`Developer Backend-Events and Callbacks`Events Required for Subscription Authorization.

* Subscribe[Get app\_ticket](/documents/app-integration-dev/wps365/server/app/event/get-ticket), used to obtain a dynamic credential issued by the Open Platform.
* Subscribe[Application Authorization Status Changed](/documents/app-integration-dev/wps365/server/app/event/authorize-update), used to obtain authorized enterprise information.

3, in`Developer Backend-Version Control`Create Version and Apply for Release.

4Call[Push app\_ticket](/documents/app-integration-dev/wps365/server/certification-authorization/get-token/push-app-ticket)Interface, Activate Above to Obtain app\_ticket Event. The open platform will periodically push app\_ticketThe application needs to respond normally and use the latest. app\_ticketSee Details[General Parameter Description](/documents/app-integration-dev/wps365/server/api-description/noun-description).

5,WPS When the tenant enterprise installs or updates an application version, the application authorization status change event is triggered. The application needs to respond correctly and persistently save. company\_id.

6Please provide the text in the next message for translation, and I will translate it from Simplified Chinese to American English according to the specified rules. 4,5 The steps obtained app\_ticket and company\_id, Call [Third-party Application Obtains Tenant'saccess\_token](/documents/app-integration-dev/wps365/server/certification-authorization/get-token/isvapp-tenant-access-token) Get Application Authorization Credential access\_token.

access\_token Valid until 2 Hour(s), re-issue required upon expiration:

* If Original access\_token Not expired, original access\_token Still usable until the original expiration date.
* Refresh access\_token The value and original access\_token**Inconsistency**Please pay attention to the distinction.
