# PublishArticleRequest

The publication of a draft article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**can_read** | **str** | The visibility level for the new post (if supported by the provider).           - &#x60;anyone&#x60; is visible to anyone.           - &#x60;relations_only&#x60; is visible only to the user&#39;s relations. | [optional] 
**can_comment** | **str** | The comment control level for the new post (if supported by the provider).           - &#x60;anyone&#x60; anyone can comment.           - &#x60;relations_only&#x60; only to the user&#39;s relations can comment.           - &#x60;no_one&#x60; no one can comment. | [optional] 
**share_text** | **str** | The text of the post that shares the article. | [optional] 

## Example

```python
from unipile.models.publish_article_request import PublishArticleRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PublishArticleRequest from a JSON string
publish_article_request_instance = PublishArticleRequest.from_json(json)
# print the JSON string representation of the object
print(PublishArticleRequest.to_json())

# convert the object into a dict
publish_article_request_dict = publish_article_request_instance.to_dict()
# create an instance of PublishArticleRequest from a dict
publish_article_request_from_dict = PublishArticleRequest.from_dict(publish_article_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


