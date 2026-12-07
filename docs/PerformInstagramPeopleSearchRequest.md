# PerformInstagramPeopleSearchRequest

The accounts search request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **str** | The keywords to search accounts for. | 

## Example

```python
from unipile.models.perform_instagram_people_search_request import PerformInstagramPeopleSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PerformInstagramPeopleSearchRequest from a JSON string
perform_instagram_people_search_request_instance = PerformInstagramPeopleSearchRequest.from_json(json)
# print the JSON string representation of the object
print(PerformInstagramPeopleSearchRequest.to_json())

# convert the object into a dict
perform_instagram_people_search_request_dict = perform_instagram_people_search_request_instance.to_dict()
# create an instance of PerformInstagramPeopleSearchRequest from a dict
perform_instagram_people_search_request_from_dict = PerformInstagramPeopleSearchRequest.from_dict(perform_instagram_people_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


