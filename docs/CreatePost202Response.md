# CreatePost202Response

The resolved draft of a post that is either pending publication or has already been published.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**object** | **str** |  | 
**draft_id** | **str** | Opaque draft identifier returned when creating a post. | 
**status** | **str** | The publication status of the draft. PUBLISHED: the post is published and returned in &#x60;post&#x60;. SCHEDULED: the provider accepted publication for a future time. PROCESSING: the provider is still processing the post media. UNKNOWN: the provider has not confirmed the publication yet. PROCESSING and UNKNOWN do not mean the publication failed: resolve the draft again later instead of creating the post again. | 
**post** | [**CreatePost202ResponsePost**](CreatePost202ResponsePost.md) |  | [optional] 

## Example

```python
from unipile.models.create_post202_response import CreatePost202Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePost202Response from a JSON string
create_post202_response_instance = CreatePost202Response.from_json(json)
# print the JSON string representation of the object
print(CreatePost202Response.to_json())

# convert the object into a dict
create_post202_response_dict = create_post202_response_instance.to_dict()
# create an instance of CreatePost202Response from a dict
create_post202_response_from_dict = CreatePost202Response.from_dict(create_post202_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


