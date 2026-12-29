# CreateArticle201Response

A native article on the account provider.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**object** | **str** | The type of the object. | 
**id** | **str** | The ID of the article. | 
**title** | **str** | The title of the article. | 
**state** | **str** | Whether the article is a draft or published. | 
**author** | [**CreateArticle201ResponseAuthor**](CreateArticle201ResponseAuthor.md) |  | 
**url** | **str** | The text content of the message, when available. | 
**edit_url** | **str** | The URL to edit the article, if available. | [optional] 
**post_id** | **str** | The text content of the message, when available. | 
**created_at** | **datetime** | The creation date of the article. | 
**published_at** | **datetime** | The creation date of the article. | 

## Example

```python
from unipile.models.create_article201_response import CreateArticle201Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateArticle201Response from a JSON string
create_article201_response_instance = CreateArticle201Response.from_json(json)
# print the JSON string representation of the object
print(CreateArticle201Response.to_json())

# convert the object into a dict
create_article201_response_dict = create_article201_response_instance.to_dict()
# create an instance of CreateArticle201Response from a dict
create_article201_response_from_dict = CreateArticle201Response.from_dict(create_article201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


