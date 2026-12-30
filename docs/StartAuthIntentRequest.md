# StartAuthIntentRequest

Start provider authentication or connect an active browser session with UniLogin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** | The provider to connect with UniLogin. | 
**credentials** | [**FacebookCredentials**](FacebookCredentials.md) |  | 
**config** | [**UniLoginBrowserExtensionConfig**](UniLoginBrowserExtensionConfig.md) |  | [optional] 
**user_agent** | **str** | The exact user agent of the browser used to retrieve the cookies. You can get it in the browser&#39;s console with &#x60;console.log(navigator.userAgent)&#x60;. In Hosted Auth, this is collected automatically from the user&#39;s browser or replaced by the custom value when linking a new account and the link allows it. When reconnecting an Account, the user agent it already uses is kept. | [optional] 
**device_session** | [**BrowserDeviceSession**](BrowserDeviceSession.md) |  | [optional] 
**google_account_index** | **int** | Index of the Google account to connect when the browser session holds several Google accounts: the N of &#x60;messages.google.com/web/u/N&#x60;. Without it (nor &#x60;google_account_email&#x60;), the first account of the session with a Google Messages phone is used. | [optional] 
**google_account_email** | **str** | Email of the Google account to connect, when the browser session holds several Google accounts and its index is unknown. The account is looked up among the session&#39;s accounts. | [optional] 
**user_timezone** | **str** | The time zone of the current user can be used on a few specific features (e.g. scheduled actions). Setting it at authentication avoids having to do it on a case-by-case basis later on. | [optional] 
**user_language** | **str** | Primary browser language captured with the session cookies. | [optional] 
**user_languages** | **List[str]** | Ordered browser language preferences captured with the session cookies. | [optional] 
**oauth_callback_redirect_uri** | **str** | The URL to redirect to after the user has authenticated using the Provider&#39;s OAuth screen. | 
**login_hint** | **str** | Uses the hint to simplify the login flow either by prefilling the email / username / phone number field in the authentication form. | [optional] 
**mailbox_id** | **str** | The identifier (email address, user principal name, or object ID) of a delegated or shared mailbox to connect instead of the authenticating user’s own mailbox. The user must have delegated access. The Microsoft OAuth configuration must include Mail.Read.Shared or Mail.ReadWrite.Shared, and User.ReadBasic.All. | [optional] 
**account_scope_id** | **str** | The Scope assigned to a newly linked account. Cannot be specified when reconnecting an existing account. | [optional] 
**state** | **str** | State data sent in the account.add or account.reconnect webhook after completion. | [optional] 
**account_id** | **str** | The existing LinkedIn, Instagram, Facebook or Google Messages Account to reconnect. Omit it to link a new Account. | [optional] 
**unilogin** | **bool** | Use the UniLogin extension instead of submitting credentials. | 

## Example

```python
from unipile.models.start_auth_intent_request import StartAuthIntentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StartAuthIntentRequest from a JSON string
start_auth_intent_request_instance = StartAuthIntentRequest.from_json(json)
# print the JSON string representation of the object
print(StartAuthIntentRequest.to_json())

# convert the object into a dict
start_auth_intent_request_dict = start_auth_intent_request_instance.to_dict()
# create an instance of StartAuthIntentRequest from a dict
start_auth_intent_request_from_dict = StartAuthIntentRequest.from_dict(start_auth_intent_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


