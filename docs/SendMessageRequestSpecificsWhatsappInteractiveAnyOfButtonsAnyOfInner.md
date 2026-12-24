# SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInner

An action offered to the recipient.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Open a web page. | 
**text** | **str** | Label displayed on the button. | 
**url** | **str** | Absolute HTTP or HTTPS URL. | 
**phone_number** | **str** | International phone number in E.164 format. | 
**code** | **str** | Value copied when selected. | 
**name** | **str** | Custom WhatsApp flow name, such as galaxy_message. Use the dedicated types for built-in actions. | 
**params** | **Dict[str, object]** | Parameters expected by the named flow. Availability depends on WhatsApp. | 

## Example

```python
from unipile.models.send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner import SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInner

# TODO update the JSON string below
json = "{}"
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInner from a JSON string
send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_instance = SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInner.from_json(json)
# print the JSON string representation of the object
print(SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInner.to_json())

# convert the object into a dict
send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_dict = send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_instance.to_dict()
# create an instance of SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInner from a dict
send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_from_dict = SendMessageRequestSpecificsWhatsappInteractiveAnyOfButtonsAnyOfInner.from_dict(send_message_request_specifics_whatsapp_interactive_any_of_buttons_any_of_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


