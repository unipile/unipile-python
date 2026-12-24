# SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf2

Reply to a native flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Submit a native flow response. | 
**name** | **str** | Custom WhatsApp flow name, such as galaxy_message. Use the dedicated types for built-in actions. | 
**params** | **Dict[str, object]** | Parameters expected by the named flow. Availability depends on WhatsApp. | 
**version** | **int** | Response format version. | [optional] 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of2 import SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf2

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf2 from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of2_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf2.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf2.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of2_dict = send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of2_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf2 from a dict
send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of2_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOf2ResponseAnyOf2.from_dict(send_message_request_specifics_whatsapp_interactive_any_of2_response_any_of2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


