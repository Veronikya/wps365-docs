原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/certification-authorization/app-authorization/self-authorization-flow

# Enterprise Self-Built Application Authorization Process

The enterprise self-built application obtains the application authorization certificate through the following process access\_tokenPlease provide the text to be translated from Simplified Chinese to English (US).

1, In `Developer Console-Permission Request`Request Required Permissions.

2, In `Developer Console-Version Control`Create Version and Request Release.

3Once approved by the enterprise administrator, it can be invoked. [Obtain Tenant for Custom Applicationaccess\_token](/documents/app-integration-dev/wps365/server/certification-authorization/get-token/selfapp-tenant-access-token) Obtain or Update Application License Credentials access\_token.

access\_token Validity: 2 Hours, re-acquisition required if expired:

* If Original access\_token Unexpired, Original access\_token Still valid, until the original expiry date.
* Retrieve access\_token The value and original access\_token**Inconsistent**Please distinguish use
