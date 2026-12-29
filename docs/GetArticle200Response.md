# GetArticle200Response

A native article on the account provider.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**object** | **str** | The type of the object. | 
**id** | **str** | The ID of the article. | 
**title** | **str** | The title of the article. | 
**state** | **str** | Whether the article is a draft or published. | 
**author** | [**CreateArticle201ResponseAuthor**](CreateArticle201ResponseAuthor.md) |  | 
**url** | **str** | The public URL of the article, once published. | 
**edit_url** | **str** | The URL to edit the article, if available. | [optional] 
**post_id** | **str** | The ID of the post that shares the article. Null for drafts or when the provider does not return a usable post ID. | 
**created_at** | **datetime** | The creation date of the article. | 
**published_at** | **datetime** | The publication date of the article. | 

## Example

```python
from unipile.models.get_article200_response import GetArticle200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetArticle200Response from a JSON string
get_article200_response_instance = GetArticle200Response.from_json(json)
# print the JSON string representation of the object
print(GetArticle200Response.to_json())

# convert the object into a dict
get_article200_response_dict = get_article200_response_instance.to_dict()
# create an instance of GetArticle200Response from a dict
get_article200_response_from_dict = GetArticle200Response.from_dict(get_article200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


