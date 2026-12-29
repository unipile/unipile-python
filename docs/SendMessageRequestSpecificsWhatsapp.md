# SendMessageRequestSpecificsWhatsapp

Options for sending a message in a WhatsApp chat.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**album** | **bool** | Group two or more images or videos in one album. Each file keeps its own message ID. Text captions the first file. Omit interactive when using an album. | [optional] 
**interactive** | [**SendMessageRequestSpecificsWhatsappInteractive**](SendMessageRequestSpecificsWhatsappInteractive.md) |  | [optional] 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp import SendMessageRequestSpecificsWhatsapp

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsapp from a JSON string
send_message_request_specifics_whatsapp_instance = SendMessageRequestSpecificsWhatsapp.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsapp.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_dict = send_message_request_specifics_whatsapp_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsapp from a dict
send_message_request_specifics_whatsapp_from_dict = SendMessageRequestSpecificsWhatsapp.from_dict(send_message_request_specifics_whatsapp_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


