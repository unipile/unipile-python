# WhatsApp1Interactive

Interactive content provided by WhatsApp. The message body is in text. Receiving an action does not imply that it can be sent or executed through the API.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Format of the interactive message. A response represents a selection. | 
**title** | **str** | Heading above the message text. | [optional] 
**footer** | **str** | Footer below the message text. | [optional] 
**buttons** | [**List[WhatsApp1InteractiveButtonsInner]**](WhatsApp1InteractiveButtonsInner.md) | Message buttons. For card buttons, read cards[].buttons. For replies, read selected_button. | 
**location** | [**WhatsApp1InteractiveLocation**](WhatsApp1InteractiveLocation.md) |  | [optional] 
**subtitle** | **str** | Secondary heading. | [optional] 
**cards** | [**List[WhatsApp1InteractiveCardsInner]**](WhatsApp1InteractiveCardsInner.md) | Cards below the message bubble. Card header images and videos appear in attachments in display order. | [optional] 
**selected_button** | [**WhatsApp1InteractiveSelectedButton**](WhatsApp1InteractiveSelectedButton.md) |  | [optional] 

## Example

```python
from unipile.models.whats_app1_interactive import WhatsApp1Interactive

# TODO update the JSON string below
json = "{}"
# create an instance of WhatsApp1Interactive from a JSON string
whats_app1_interactive_instance = WhatsApp1Interactive.from_json(json)
# print the JSON string representation of the object
print(WhatsApp1Interactive.to_json())

# convert the object into a dict
whats_app1_interactive_dict = whats_app1_interactive_instance.to_dict()
# create an instance of WhatsApp1Interactive from a dict
whats_app1_interactive_from_dict = WhatsApp1Interactive.from_dict(whats_app1_interactive_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


