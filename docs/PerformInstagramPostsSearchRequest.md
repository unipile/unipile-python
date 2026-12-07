# PerformInstagramPostsSearchRequest

The posts search request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **str** | A word, or a hashtag starting with &#x60;#&#x60;, to search posts for. | 

## Example

```python
from unipile.models.perform_instagram_posts_search_request import PerformInstagramPostsSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PerformInstagramPostsSearchRequest from a JSON string
perform_instagram_posts_search_request_instance = PerformInstagramPostsSearchRequest.from_json(json)
# print the JSON string representation of the object
print(PerformInstagramPostsSearchRequest.to_json())

# convert the object into a dict
perform_instagram_posts_search_request_dict = perform_instagram_posts_search_request_instance.to_dict()
# create an instance of PerformInstagramPostsSearchRequest from a dict
perform_instagram_posts_search_request_from_dict = PerformInstagramPostsSearchRequest.from_dict(perform_instagram_posts_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


