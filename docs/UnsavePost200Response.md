# UnsavePost200Response

Confirms the post has been unsaved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**object** | **str** | The type of the response. | 

## Example

```python
from unipile.models.unsave_post200_response import UnsavePost200Response

# TODO update the JSON string below
json = "{}"
# create an instance of UnsavePost200Response from a JSON string
unsave_post200_response_instance = UnsavePost200Response.from_json(json)
# print the JSON string representation of the object
print(UnsavePost200Response.to_json())

# convert the object into a dict
unsave_post200_response_dict = unsave_post200_response_instance.to_dict()
# create an instance of UnsavePost200Response from a dict
unsave_post200_response_from_dict = UnsavePost200Response.from_dict(unsave_post200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


