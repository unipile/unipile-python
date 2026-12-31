# Google1

Start browser-based authorization with Google.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**oauth_callback_redirect_uri** | **str** | The URL to redirect to after the user has authenticated using the Provider&#39;s OAuth screen. | 
**login_hint** | **str** | Uses the hint to simplify the login flow either by prefilling the email / username / phone number field in the authentication form. | [optional] 
**config** | [**GoogleConfig**](GoogleConfig.md) |  | [optional] 
**provider** | **str** | Authenticate a Google account. | 

## Example

```python
from unipile.models.google1 import Google1

# TODO update the JSON string below
json = "{}"
# create an instance of Google1 from a JSON string
google1_instance = Google1.from_json(json)
# print the JSON string representation of the object
print(Google1.to_json())

# convert the object into a dict
google1_dict = google1_instance.to_dict()
# create an instance of Google1 from a dict
google1_from_dict = Google1.from_dict(google1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


