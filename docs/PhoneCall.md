# PhoneCall

A phone call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Start a phone call. | 
**text** | **str** | Label displayed on the button. | 
**phone_number** | **str** | International phone number in E.164 format. | 

## Example

```python
from unipile.models.phone_call import PhoneCall

# TODO update the JSON string below
json = "{}"
# create an instance of PhoneCall from a JSON string
phone_call_instance = PhoneCall.from_json(json)
# print the JSON string representation of the object
print(PhoneCall.to_json())

# convert the object into a dict
phone_call_dict = phone_call_instance.to_dict()
# create an instance of PhoneCall from a dict
phone_call_from_dict = PhoneCall.from_dict(phone_call_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


