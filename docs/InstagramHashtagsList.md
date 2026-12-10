# InstagramHashtagsList

The hashtags suggested for the connected account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InstagramHashtag]**](InstagramHashtag.md) |  | 
**total_count** | **float** | Total number of results if supported by the provider. | [optional] 
**next_cursor** | **str** | Cursor to get the next page of results if supported. Else use &#x60;offset&#x60;. | [optional] 

## Example

```python
from unipile.models.instagram_hashtags_list import InstagramHashtagsList

# TODO update the JSON string below
json = "{}"
# create an instance of InstagramHashtagsList from a JSON string
instagram_hashtags_list_instance = InstagramHashtagsList.from_json(json)
# print the JSON string representation of the object
print(InstagramHashtagsList.to_json())

# convert the object into a dict
instagram_hashtags_list_dict = instagram_hashtags_list_instance.to_dict()
# create an instance of InstagramHashtagsList from a dict
instagram_hashtags_list_from_dict = InstagramHashtagsList.from_dict(instagram_hashtags_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


