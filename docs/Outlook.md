# Outlook

Start browser-based authorization with Microsoft. Shared mailbox scopes are requested only when the connection targets a shared mailbox.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**oauth_callback_redirect_uri** | **str** | The URL to redirect to after the user has authenticated using the Provider&#39;s OAuth screen. | 
**login_hint** | **str** | Uses the hint to simplify the login flow either by prefilling the email / username / phone number field in the authentication form. | [optional] 
**config** | [**OutlookConfig**](OutlookConfig.md) |  | [optional] 
**provider** | **str** | Authenticate an Outlook account. | 
**mailbox_id** | **str** | The identifier (email address, user principal name, or object ID) of a delegated or shared mailbox to connect instead of the authenticating user’s own mailbox. The user must have delegated access. The Microsoft OAuth configuration must include Mail.Read.Shared or Mail.ReadWrite.Shared, and User.ReadBasic.All. | [optional] 

## Example

```python
from unipile.models.outlook import Outlook

# TODO update the JSON string below
json = "{}"
# create an instance of Outlook from a JSON string
outlook_instance = Outlook.from_json(json)
# print the JSON string representation of the object
print(Outlook.to_json())

# convert the object into a dict
outlook_dict = outlook_instance.to_dict()
# create an instance of Outlook from a dict
outlook_from_dict = Outlook.from_dict(outlook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


