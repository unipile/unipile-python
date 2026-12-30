# GetSavedPostsList200Response

A page of saved posts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[PostPreview]**](PostPreview.md) |  | 
**total_count** | **float** | Total number of results if supported by the provider. | [optional] 
**next_cursor** | **str** | Cursor to get the next page of results if supported. Else use &#x60;offset&#x60;. | [optional] 

## Example

```python
from unipile.models.get_saved_posts_list200_response import GetSavedPostsList200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSavedPostsList200Response from a JSON string
get_saved_posts_list200_response_instance = GetSavedPostsList200Response.from_json(json)
# print the JSON string representation of the object
print(GetSavedPostsList200Response.to_json())

# convert the object into a dict
get_saved_posts_list200_response_dict = get_saved_posts_list200_response_instance.to_dict()
# create an instance of GetSavedPostsList200Response from a dict
get_saved_posts_list200_response_from_dict = GetSavedPostsList200Response.from_dict(get_saved_posts_list200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


