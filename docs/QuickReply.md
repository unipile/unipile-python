# QuickReply

A quick reply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Send a quick reply when selected. | 
**text** | **str** | Label displayed on the button. | 
**id** | **str** | Unique reply ID returned in specifics.interactive.selected_button.id. | 

## Example

```python
from unipile.models.quick_reply import QuickReply

# TODO update the JSON string below
json = "{}"
# create an instance of QuickReply from a JSON string
quick_reply_instance = QuickReply.from_json(json)
# print the JSON string representation of the object
print(QuickReply.to_json())

# convert the object into a dict
quick_reply_dict = quick_reply_instance.to_dict()
# create an instance of QuickReply from a dict
quick_reply_from_dict = QuickReply.from_dict(quick_reply_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


