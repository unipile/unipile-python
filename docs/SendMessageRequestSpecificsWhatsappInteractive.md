# SendMessageRequestSpecificsWhatsappInteractive

Choose buttons, a carousel or a response. Include a text alternative for unsupported clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | Heading above the message text. | [optional] 
**footer** | **str** | Footer below the message text. | [optional] 
**subtitle** | **str** | Secondary heading. | [optional] 
**location** | [**WhatsApp1InteractiveLocation**](WhatsApp1InteractiveLocation.md) |  | [optional] 
**buttons** | [**SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtons**](SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtons.md) |  | 
**cards** | [**List[SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner]**](SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner.md) | Upload one image or video per card in attachments, in display order. | 
**response** | [**SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response**](SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response.md) |  | 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive import SendMessageRequestSpecificsWhatsappInteractive

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractive from a JSON string
send_message_request_specifics_whatsapp_interactive_instance = SendMessageRequestSpecificsWhatsappInteractive.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractive.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_dict = send_message_request_specifics_whatsapp_interactive_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractive from a dict
send_message_request_specifics_whatsapp_interactive_from_dict = SendMessageRequestSpecificsWhatsappInteractive.from_dict(send_message_request_specifics_whatsapp_interactive_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


