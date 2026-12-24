# SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInnerAnyOf

A provider-defined action such as a form or catalog.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Invoke a named flow. | 
**name** | **str** | Custom WhatsApp flow name, such as galaxy_message. Use the dedicated types for built-in actions. | 
**params** | **Dict[str, object]** | Parameters expected by the named flow. Availability depends on WhatsApp. | 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_any_of import SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInnerAnyOf

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInnerAnyOf from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_any_of_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInnerAnyOf.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInnerAnyOf.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_any_of_dict = send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_any_of_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInnerAnyOf from a dict
send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_any_of_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInnerAnyOf.from_dict(send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_any_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


