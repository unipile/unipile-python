# PerformFacebookPagesSearchRequest

The criteria of the search.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **str** | The keywords to search pages for. | 
**location** | **List[str]** | Only return the pages located in one of these cities. Use the IDs of &#x60;location&#x60; search parameters. | [optional] 

## Example

```python
from unipile.models.perform_facebook_pages_search_request import PerformFacebookPagesSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PerformFacebookPagesSearchRequest from a JSON string
perform_facebook_pages_search_request_instance = PerformFacebookPagesSearchRequest.from_json(json)
# print the JSON string representation of the object
print(PerformFacebookPagesSearchRequest.to_json())

# convert the object into a dict
perform_facebook_pages_search_request_dict = perform_facebook_pages_search_request_instance.to_dict()
# create an instance of PerformFacebookPagesSearchRequest from a dict
perform_facebook_pages_search_request_from_dict = PerformFacebookPagesSearchRequest.from_dict(perform_facebook_pages_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


