# SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner

The card header displays the image or video at the same index in attachments.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | Heading above the message text. | [optional] 
**footer** | **str** | Footer below the message text. | [optional] 
**text** | **str** | Card body. | [optional] 
**buttons** | [**SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtons**](SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtons.md) |  | 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of1_cards_inner import SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of1_cards_inner_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of1_cards_inner_dict = send_message_request_specifics_whatsapp_interactive_any_of1_cards_inner_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner from a dict
send_message_request_specifics_whatsapp_interactive_any_of1_cards_inner_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOf1CardsInner.from_dict(send_message_request_specifics_whatsapp_interactive_any_of1_cards_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


