# WhatsApp1InteractiveLocation

Location shown in the header instead of an uploaded file.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**latitude** | **float** | Latitude in degrees. | 
**longitude** | **float** | Longitude in degrees. | 
**name** | **str** | Place name. | [optional] 
**address** | **str** | Street address. | [optional] 

## Example

```python
from unipile.models.whats_app1_interactive_location import WhatsApp1InteractiveLocation

# TODO update the JSON string below
json = "{}"
# create an instance of WhatsApp1InteractiveLocation from a JSON string
whats_app1_interactive_location_instance = WhatsApp1InteractiveLocation.from_json(json)
# print the JSON string representation of the object
print(WhatsApp1InteractiveLocation.to_json())

# convert the object into a dict
whats_app1_interactive_location_dict = whats_app1_interactive_location_instance.to_dict()
# create an instance of WhatsApp1InteractiveLocation from a dict
whats_app1_interactive_location_from_dict = WhatsApp1InteractiveLocation.from_dict(whats_app1_interactive_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


