# GoogleMessages

Authenticate with the Google session cookies, then confirm the emoji shown on the phone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** | The provider to authenticate with. | 
**user_agent** | **str** | The user agent of the browser used during Hosted Auth. It can be collected with &#x60;navigator.userAgent&#x60;. | [optional] 
**credentials** | [**CookieAuthentication**](CookieAuthentication.md) |  | 
**device_session** | [**BrowserDeviceSession**](BrowserDeviceSession.md) |  | [optional] 
**google_account_index** | **int** | Index of the Google account to connect when the browser session holds several Google accounts: the N of &#x60;messages.google.com/web/u/N&#x60;. Without it (nor &#x60;google_account_email&#x60;), the first account of the session with a Google Messages phone is used. | [optional] 
**google_account_email** | **str** | Email of the Google account to connect, when the browser session holds several Google accounts and its index is unknown. The account is looked up among the session&#39;s accounts. | [optional] 
**config** | [**GoogleMessagesConfig**](GoogleMessagesConfig.md) |  | [optional] 

## Example

```python
from unipile.models.google_messages import GoogleMessages

# TODO update the JSON string below
json = "{}"
# create an instance of GoogleMessages from a JSON string
google_messages_instance = GoogleMessages.from_json(json)
# print the JSON string representation of the object
print(GoogleMessages.to_json())

# convert the object into a dict
google_messages_dict = google_messages_instance.to_dict()
# create an instance of GoogleMessages from a dict
google_messages_from_dict = GoogleMessages.from_dict(google_messages_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


