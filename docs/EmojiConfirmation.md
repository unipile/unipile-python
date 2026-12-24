# EmojiConfirmation

The user needs to confirm an emoji shown by the provider on the linked device before authentication can continue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 

## Example

```python
from unipile.models.emoji_confirmation import EmojiConfirmation

# TODO update the JSON string below
json = "{}"
# create an instance of EmojiConfirmation from a JSON string
emoji_confirmation_instance = EmojiConfirmation.from_json(json)
# print the JSON string representation of the object
print(EmojiConfirmation.to_json())

# convert the object into a dict
emoji_confirmation_dict = emoji_confirmation_instance.to_dict()
# create an instance of EmojiConfirmation from a dict
emoji_confirmation_from_dict = EmojiConfirmation.from_dict(emoji_confirmation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


