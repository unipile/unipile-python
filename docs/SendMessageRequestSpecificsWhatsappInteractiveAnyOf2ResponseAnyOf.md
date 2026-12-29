# SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf

Reply to a button.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Select a quick reply. | 
**id** | **str** | Button ID. | 
**index** | **int** | Zero-based position in the original message or card buttons array. | 
**card_index** | **int** | Zero-based position in the original cards array. Omit for legacy buttons. | [optional] 
**legacy** | **bool** | Use only for an original legacy buttons message. | [optional] 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of import SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of_dict = send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf from a dict
send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf.from_dict(send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


