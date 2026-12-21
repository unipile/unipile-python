# MessagePoll

Poll created by the message. Votes are not included.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**question** | **str** | Question asked by the poll. | 
**options** | **List[str]** | Options offered by the poll, in order. | 
**selectable_count** | **int** | Maximum number of options a participant can select. 0 means there is no limit. | 

## Example

```python
from unipile.models.message_poll import MessagePoll

# TODO update the JSON string below
json = "{}"
# create an instance of MessagePoll from a JSON string
message_poll_instance = MessagePoll.from_json(json)
# print the JSON string representation of the object
print(MessagePoll.to_json())

# convert the object into a dict
message_poll_dict = message_poll_instance.to_dict()
# create an instance of MessagePoll from a dict
message_poll_from_dict = MessagePoll.from_dict(message_poll_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


