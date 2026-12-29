# CreateArticleRequest

The article to create.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**can_read** | **str** | The visibility level for the new post (if supported by the provider).           - &#x60;anyone&#x60; is visible to anyone.           - &#x60;relations_only&#x60; is visible only to the user&#39;s relations. | [optional] 
**can_comment** | **str** | The comment control level for the new post (if supported by the provider).           - &#x60;anyone&#x60; anyone can comment.           - &#x60;relations_only&#x60; only to the user&#39;s relations can comment.           - &#x60;no_one&#x60; no one can comment. | [optional] 
**title** | **str** | The title of the article. | 
**content** | **str** | The body of the article in HTML. Reference an uploaded inline image by its content_id using an img element with src&#x3D;\&quot;cid:&lt;content_id&gt;\&quot;. Supported HTML elements and formatting depend on the provider. | 
**cover** | [**CreateArticleRequestCover**](CreateArticleRequestCover.md) |  | [optional] 
**cover_caption** | **str** | The caption shown under the cover image. Requires &#x60;cover&#x60;. | [optional] 
**images** | [**List[CreateArticleRequestImagesInner]**](CreateArticleRequestImagesInner.md) | The images of the body, referred to from &#x60;content&#x60; as &#x60;&lt;img src&#x3D;\&quot;cid:&lt;content_id&gt;\&quot;&gt;&#x60;. In multipart, send them as &#x60;images[0]&#x60;, &#x60;images[1]&#x60;... with their &#x60;images[0][content_id]&#x60;, &#x60;images[1][content_id]&#x60;... | [optional] 
**share_text** | **str** | The text of the post that shares the article on publication. Not accepted for a draft: pass it when publishing the draft. | [optional] 
**post_as** | **str** | The ID of the account or organization on whose behalf the article is written, if supported by the provider. | [optional] 
**draft** | [**CreateArticleRequestDraft**](CreateArticleRequestDraft.md) |  | [optional] 

## Example

```python
from unipile.models.create_article_request import CreateArticleRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateArticleRequest from a JSON string
create_article_request_instance = CreateArticleRequest.from_json(json)
# print the JSON string representation of the object
print(CreateArticleRequest.to_json())

# convert the object into a dict
create_article_request_dict = create_article_request_instance.to_dict()
# create an instance of CreateArticleRequest from a dict
create_article_request_from_dict = CreateArticleRequest.from_dict(create_article_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


