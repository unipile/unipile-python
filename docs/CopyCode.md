# CopyCode

Copy a code.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Copy a code to the clipboard. | 
**text** | **str** | Label displayed on the button. | 
**code** | **str** | Value copied when selected. | 

## Example

```python
from unipile.models.copy_code import CopyCode

# TODO update the JSON string below
json = "{}"
# create an instance of CopyCode from a JSON string
copy_code_instance = CopyCode.from_json(json)
# print the JSON string representation of the object
print(CopyCode.to_json())

# convert the object into a dict
copy_code_dict = copy_code_instance.to_dict()
# create an instance of CopyCode from a dict
copy_code_from_dict = CopyCode.from_dict(copy_code_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


