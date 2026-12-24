# GoogleMessagesConfig

Google Messages specific configuration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**custom_proxy** | [**CustomProxy1**](CustomProxy1.md) |  | [optional] 
**auto_proxy_config** | [**AutomaticProxyConfiguration**](AutomaticProxyConfiguration.md) |  | [optional] 
**allow_methods** | **List[str]** | The authentication methods to show in the hosted auth, in this order.           &#x60;unilogin&#x60; : Connect the active browser session through the UniLogin extension           &#x60;cookies&#x60; : Cookies Authentication          | [optional] [default to ["unilogin","cookies"]]
**device_name** | **str** | Name of the connection in the phone&#39;s Google Messages device list. Defaults to the name of the application connecting the account. | [optional] 

## Example

```python
from unipile.models.google_messages_config import GoogleMessagesConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GoogleMessagesConfig from a JSON string
google_messages_config_instance = GoogleMessagesConfig.from_json(json)
# print the JSON string representation of the object
print(GoogleMessagesConfig.to_json())

# convert the object into a dict
google_messages_config_dict = google_messages_config_instance.to_dict()
# create an instance of GoogleMessagesConfig from a dict
google_messages_config_from_dict = GoogleMessagesConfig.from_dict(google_messages_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


