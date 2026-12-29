# CreateArticleRequestImagesInner

An image of the body of the article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | Content of the file encoded as base64. For large files, prefer using multipart, learn more here: https://developer.unipile.com/v2.0/reference/api-usage#sending-files | 
**content_type** | **str** | &lt;a href&#x3D;\&quot;https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types\&quot;&gt;MIME type&lt;/a&gt; of the file. | 
**filename** | **str** | Name of the file (including extension). | 
**content_id** | **str** | The Content-ID (CID) of the image, without the surrounding angle brackets, referenced from &#x60;content&#x60; with &#x60;cid:&lt;content_id&gt;&#x60;, for example &#x60;&lt;img src&#x3D;\&quot;cid:chart\&quot;&gt;&#x60;. | 

## Example

```python
from unipile.models.create_article_request_images_inner import CreateArticleRequestImagesInner

# TODO update the JSON string below
json = "{}"
# create an instance of CreateArticleRequestImagesInner from a JSON string
create_article_request_images_inner_instance = CreateArticleRequestImagesInner.from_json(json)
# print the JSON string representation of the object
print(CreateArticleRequestImagesInner.to_json())

# convert the object into a dict
create_article_request_images_inner_dict = create_article_request_images_inner_instance.to_dict()
# create an instance of CreateArticleRequestImagesInner from a dict
create_article_request_images_inner_from_dict = CreateArticleRequestImagesInner.from_dict(create_article_request_images_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


