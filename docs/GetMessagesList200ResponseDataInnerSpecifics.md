# GetMessagesList200ResponseDataInnerSpecifics


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The category of the message: a regular message, an email, a connection invitation, or an InMail lifecycle event. | 
**subject** | **str** | The subject of the mock message. | 
**interactive** | [**WhatsApp1Interactive**](WhatsApp1Interactive.md) |  | [optional] 
**unavailable_on_linked_devices** | **bool** | True when WhatsApp displays “Open WhatsApp on your phone to view this message.” The message content is only available on the primary phone and cannot be retrieved through the API. | [optional] 
**album_id** | **str** | Identifier of the media album the message belongs to. Messages sent together as one album share the same value. Can be used as &#x60;quote_id&#x60; to reply to the whole album. Absent when the message is not part of an album. | [optional] 

## Example

```python
from unipile.models.get_messages_list200_response_data_inner_specifics import GetMessagesList200ResponseDataInnerSpecifics

# TODO update the JSON string below
json = "{}"
# create an instance of GetMessagesList200ResponseDataInnerSpecifics from a JSON string
get_messages_list200_response_data_inner_specifics_instance = GetMessagesList200ResponseDataInnerSpecifics.from_json(json)
# print the JSON string representation of the object
print(GetMessagesList200ResponseDataInnerSpecifics.to_json())

# convert the object into a dict
get_messages_list200_response_data_inner_specifics_dict = get_messages_list200_response_data_inner_specifics_instance.to_dict()
# create an instance of GetMessagesList200ResponseDataInnerSpecifics from a dict
get_messages_list200_response_data_inner_specifics_from_dict = GetMessagesList200ResponseDataInnerSpecifics.from_dict(get_messages_list200_response_data_inner_specifics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


