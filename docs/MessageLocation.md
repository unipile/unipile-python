# MessageLocation

Location shared in the message.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**latitude** | **float** | Latitude of the shared position, in degrees. | 
**longitude** | **float** | Longitude of the shared position, in degrees. | 
**name** | **str** | Name of the shared place, when available. | [optional] 
**address** | **str** | Address of the shared place, when available. | [optional] 
**is_live** | **bool** | Whether the position was shared as a live location. | 

## Example

```python
from unipile.models.message_location import MessageLocation

# TODO update the JSON string below
json = "{}"
# create an instance of MessageLocation from a JSON string
message_location_instance = MessageLocation.from_json(json)
# print the JSON string representation of the object
print(MessageLocation.to_json())

# convert the object into a dict
message_location_dict = message_location_instance.to_dict()
# create an instance of MessageLocation from a dict
message_location_from_dict = MessageLocation.from_dict(message_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


