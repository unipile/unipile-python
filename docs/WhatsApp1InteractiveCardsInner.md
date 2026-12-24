# WhatsApp1InteractiveCardsInner

Carousel card.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | Card heading. | [optional] 
**text** | **str** | Card body. | [optional] 
**footer** | **str** | Card footer. | [optional] 
**buttons** | [**List[WhatsApp1InteractiveButtonsInner]**](WhatsApp1InteractiveButtonsInner.md) | Card buttons in display order. | 

## Example

```python
from unipile.models.whats_app1_interactive_cards_inner import WhatsApp1InteractiveCardsInner

# TODO update the JSON string below
json = "{}"
# create an instance of WhatsApp1InteractiveCardsInner from a JSON string
whats_app1_interactive_cards_inner_instance = WhatsApp1InteractiveCardsInner.from_json(json)
# print the JSON string representation of the object
print(WhatsApp1InteractiveCardsInner.to_json())

# convert the object into a dict
whats_app1_interactive_cards_inner_dict = whats_app1_interactive_cards_inner_instance.to_dict()
# create an instance of WhatsApp1InteractiveCardsInner from a dict
whats_app1_interactive_cards_inner_from_dict = WhatsApp1InteractiveCardsInner.from_dict(whats_app1_interactive_cards_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


