# CreateArticleRequestDraft

Save the article as a draft. Pass share_text, can_read and can_comment only when publishing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from unipile.models.create_article_request_draft import CreateArticleRequestDraft

# TODO update the JSON string below
json = "{}"
# create an instance of CreateArticleRequestDraft from a JSON string
create_article_request_draft_instance = CreateArticleRequestDraft.from_json(json)
# print the JSON string representation of the object
print(CreateArticleRequestDraft.to_json())

# convert the object into a dict
create_article_request_draft_dict = create_article_request_draft_instance.to_dict()
# create an instance of CreateArticleRequestDraft from a dict
create_article_request_draft_from_dict = CreateArticleRequestDraft.from_dict(create_article_request_draft_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


