# AttachmentPreview

The type of an attachment, without its content or download information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The type of the attachment. | 
**voice_note** | **bool** | The audio attachment is a voice note. | [optional] 

## Example

```python
from unipile.models.attachment_preview import AttachmentPreview

# TODO update the JSON string below
json = "{}"
# create an instance of AttachmentPreview from a JSON string
attachment_preview_instance = AttachmentPreview.from_json(json)
# print the JSON string representation of the object
print(AttachmentPreview.to_json())

# convert the object into a dict
attachment_preview_dict = attachment_preview_instance.to_dict()
# create an instance of AttachmentPreview from a dict
attachment_preview_from_dict = AttachmentPreview.from_dict(attachment_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


