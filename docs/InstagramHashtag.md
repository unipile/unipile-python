# InstagramHashtag

A hashtag suggested by Instagram for the connected account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**object** | **str** | The type of the object: &#x60;InstagramHashtag&#x60;. | 
**name** | **str** | The hashtag, starting with &#x60;#&#x60;. Give it as the &#x60;search_keyword&#x60; of Explore Posts &amp; Reels. | 
**picture_url** | **str** | The URL of the picture of the hashtag. | [optional] 

## Example

```python
from unipile.models.instagram_hashtag import InstagramHashtag

# TODO update the JSON string below
json = "{}"
# create an instance of InstagramHashtag from a JSON string
instagram_hashtag_instance = InstagramHashtag.from_json(json)
# print the JSON string representation of the object
print(InstagramHashtag.to_json())

# convert the object into a dict
instagram_hashtag_dict = instagram_hashtag_instance.to_dict()
# create an instance of InstagramHashtag from a dict
instagram_hashtag_from_dict = InstagramHashtag.from_dict(instagram_hashtag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


