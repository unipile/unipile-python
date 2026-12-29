# CreateArticleRequestCover

The cover image of the article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | Content of the file encoded as base64. For large files, prefer using multipart, learn more here: https://developer.unipile.com/v2.0/reference/api-usage#sending-files | 
**content_type** | **str** | &lt;a href&#x3D;\&quot;https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types\&quot;&gt;MIME type&lt;/a&gt; of the file. | 
**filename** | **str** | Name of the file (including extension). | 

## Example

```python
from unipile.models.create_article_request_cover import CreateArticleRequestCover

# TODO update the JSON string below
json = "{}"
# create an instance of CreateArticleRequestCover from a JSON string
create_article_request_cover_instance = CreateArticleRequestCover.from_json(json)
# print the JSON string representation of the object
print(CreateArticleRequestCover.to_json())

# convert the object into a dict
create_article_request_cover_dict = create_article_request_cover_instance.to_dict()
# create an instance of CreateArticleRequestCover from a dict
create_article_request_cover_from_dict = CreateArticleRequestCover.from_dict(create_article_request_cover_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


