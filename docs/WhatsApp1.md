# WhatsApp1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interactive** | [**WhatsApp1Interactive**](WhatsApp1Interactive.md) |  | [optional] 
**unavailable_on_linked_devices** | **bool** | True when WhatsApp displays “Open WhatsApp on your phone to view this message.” The message content is only available on the primary phone and cannot be retrieved through the API. | [optional] 
**album_id** | **str** | Identifier of the media album the message belongs to. Messages sent together as one album share the same value. Can be used as &#x60;quote_id&#x60; to reply to the whole album. Absent when the message is not part of an album. | [optional] 

## Example

```python
from unipile.models.whats_app1 import WhatsApp1

# TODO update the JSON string below
json = "{}"
# create an instance of WhatsApp1 from a JSON string
whats_app1_instance = WhatsApp1.from_json(json)
# print the JSON string representation of the object
print(WhatsApp1.to_json())

# convert the object into a dict
whats_app1_dict = whats_app1_instance.to_dict()
# create an instance of WhatsApp1 from a dict
whats_app1_from_dict = WhatsApp1.from_dict(whats_app1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


