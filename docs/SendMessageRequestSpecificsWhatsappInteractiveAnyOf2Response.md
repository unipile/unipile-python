# SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response

Answer the message identified by quote_id. Supply the selected label in text.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Select a quick reply. | 
**id** | **str** | Row ID. | 
**index** | **int** | Zero-based position in the original message or card buttons array. | 
**card_index** | **int** | Zero-based position in the original cards array. Omit for legacy buttons. | [optional] 
**legacy** | **bool** | Use only for an original legacy buttons message. | [optional] 
**description** | **str** | Selected row detail. | [optional] 
**name** | **str** | Custom WhatsApp flow name, such as galaxy_message. Use the dedicated types for built-in actions. | 
**params** | **Dict[str, object]** | Parameters expected by the named flow. Availability depends on WhatsApp. | 
**version** | **int** | Response format version. | [optional] 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of2_response import SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of2_response_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of2_response_dict = send_message_request_specifics_whatsapp_interactive_any_of2_response_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response from a dict
send_message_request_specifics_whatsapp_interactive_any_of2_response_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOf2Response.from_dict(send_message_request_specifics_whatsapp_interactive_any_of2_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


