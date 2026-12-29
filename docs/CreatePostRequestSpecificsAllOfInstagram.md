# CreatePostRequestSpecificsAllOfInstagram

Specific options to apply if the provider of the targeted account is Instagram

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**location_id** | **str** | The ID of the location to tag the post with. | [optional] 
**is_ai_generated** | **bool** | Whether to label the post as AI-generated content. The label cannot be added or removed after publication. Defaults to false. | [optional] 

## Example

```python
from unipile.models.create_post_request_specifics_all_of_instagram import CreatePostRequestSpecificsAllOfInstagram

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePostRequestSpecificsAllOfInstagram from a JSON string
create_post_request_specifics_all_of_instagram_instance = CreatePostRequestSpecificsAllOfInstagram.from_json(json)
# print the JSON string representation of the object
print(CreatePostRequestSpecificsAllOfInstagram.to_json())

# convert the object into a dict
create_post_request_specifics_all_of_instagram_dict = create_post_request_specifics_all_of_instagram_instance.to_dict()
# create an instance of CreatePostRequestSpecificsAllOfInstagram from a dict
create_post_request_specifics_all_of_instagram_from_dict = CreatePostRequestSpecificsAllOfInstagram.from_dict(create_post_request_specifics_all_of_instagram_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


