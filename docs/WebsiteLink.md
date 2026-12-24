# WebsiteLink

A website link.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Open a web page. | 
**text** | **str** | Label displayed on the button. | 
**url** | **str** | Absolute HTTP or HTTPS URL. | 

## Example

```python
from unipile.models.website_link import WebsiteLink

# TODO update the JSON string below
json = "{}"
# create an instance of WebsiteLink from a JSON string
website_link_instance = WebsiteLink.from_json(json)
# print the JSON string representation of the object
print(WebsiteLink.to_json())

# convert the object into a dict
website_link_dict = website_link_instance.to_dict()
# create an instance of WebsiteLink from a dict
website_link_from_dict = WebsiteLink.from_dict(website_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


