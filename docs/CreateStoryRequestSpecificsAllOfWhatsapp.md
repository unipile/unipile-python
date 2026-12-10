# CreateStoryRequestSpecificsAllOfWhatsapp

Specific options to apply if the provider of the targeted account is WhatsApp

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipients** | **List[Optional[str]]** | Phone numbers (international format, digits with an optional leading +) or user IDs of the people who can see the story. Must include at least one user other than the account itself. Defaults to the contacts saved in the address book of the account. | [optional] 

## Example

```python
from unipile.models.create_story_request_specifics_all_of_whatsapp import CreateStoryRequestSpecificsAllOfWhatsapp

# TODO update the JSON string below
json = "{}"
# create an instance of CreateStoryRequestSpecificsAllOfWhatsapp from a JSON string
create_story_request_specifics_all_of_whatsapp_instance = CreateStoryRequestSpecificsAllOfWhatsapp.from_json(json)
# print the JSON string representation of the object
print(CreateStoryRequestSpecificsAllOfWhatsapp.to_json())

# convert the object into a dict
create_story_request_specifics_all_of_whatsapp_dict = create_story_request_specifics_all_of_whatsapp_instance.to_dict()
# create an instance of CreateStoryRequestSpecificsAllOfWhatsapp from a dict
create_story_request_specifics_all_of_whatsapp_from_dict = CreateStoryRequestSpecificsAllOfWhatsapp.from_dict(create_story_request_specifics_all_of_whatsapp_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


