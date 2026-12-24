# SendMessageRequestSpecificsWhatsappInteractiveAnyOf

Message buttons. For a media header, upload one image, video or document in attachments.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | Heading above the message text. | [optional] 
**footer** | **str** | Footer below the message text. | [optional] 
**subtitle** | **str** | Secondary heading. | [optional] 
**location** | [**WhatsApp1InteractiveLocation**](WhatsApp1InteractiveLocation.md) |  | [optional] 
**buttons** | [**SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtons**](SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtons.md) |  | 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of import SendMessageRequestSpecificsWhatsappInteractiveAnyOf

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOf.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOf.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of_dict = send_message_request_specifics_whatsapp_interactive_any_of_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf from a dict
send_message_request_specifics_whatsapp_interactive_any_of_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOf.from_dict(send_message_request_specifics_whatsapp_interactive_any_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


