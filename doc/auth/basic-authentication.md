
# Basic Authentication



Documentation for accessing and setting credentials for accountSid_authToken.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| BasicAuthUserName | `str` | The username to use with basic authentication | `username` |
| BasicAuthPassword | `str` | The password to use with basic authentication | `password` |



**Note:** Auth credentials can be set using `BasicAuthCredentials` object, passed in as named parameter `basic_auth_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from twilioaccounts.http.auth.basic_auth import BasicAuthCredentials
from twilioaccounts.twilioaccounts_client import TwilioaccountsClient

client = TwilioaccountsClient(
    basic_auth_credentials=BasicAuthCredentials(
        username='BasicAuthUserName',
        password='BasicAuthPassword'
    )
)
```


