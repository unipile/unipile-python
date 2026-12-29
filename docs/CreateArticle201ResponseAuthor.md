# CreateArticle201ResponseAuthor

The author of the article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Whether the author is an individual or an organization. | 
**id** | **str** | The ID of the user or of the company page. | 

## Example

```python
from unipile.models.create_article201_response_author import CreateArticle201ResponseAuthor

# TODO update the JSON string below
json = "{}"
# create an instance of CreateArticle201ResponseAuthor from a JSON string
create_article201_response_author_instance = CreateArticle201ResponseAuthor.from_json(json)
# print the JSON string representation of the object
print(CreateArticle201ResponseAuthor.to_json())

# convert the object into a dict
create_article201_response_author_dict = create_article201_response_author_instance.to_dict()
# create an instance of CreateArticle201ResponseAuthor from a dict
create_article201_response_author_from_dict = CreateArticle201ResponseAuthor.from_dict(create_article201_response_author_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


