# SendMessageRequestSpecificsWhatsappInteractiveAnyOf1

A carousel. Set the top-level text for the message bubble above the cards.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | Heading above the message text. | [optional] 
**footer** | **str** | Footer below the message text. | [optional] 
**cards** | [**List[SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner]**](SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner.md) | Upload one image or video per card in attachments, in display order. | 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of1 import SendMessageRequestSpecificsWhatsappInteractiveAnyOf1

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf1 from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of1_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOf1.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOf1.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of1_dict = send_message_request_specifics_whatsapp_interactive_any_of1_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf1 from a dict
send_message_request_specifics_whatsapp_interactive_any_of1_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOf1.from_dict(send_message_request_specifics_whatsapp_interactive_any_of1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


