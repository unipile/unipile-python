# CreateRelationRequest201ResponseSpecifics

LinkedIn-specific data returned when sending a relation request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**usage_threshold** | **float** | Invitation usage threshold reported by LinkedIn, expressed as a percentage of the provider limit (for example, 50, 75, 90 or 95). Only returned when LinkedIn signals a threshold after sending an invitation. This is not a continuously updated usage percentage. | [optional] 

## Example

```python
from unipile.models.create_relation_request201_response_specifics import CreateRelationRequest201ResponseSpecifics

# TODO update the JSON string below
json = "{}"
# create an instance of CreateRelationRequest201ResponseSpecifics from a JSON string
create_relation_request201_response_specifics_instance = CreateRelationRequest201ResponseSpecifics.from_json(json)
# print the JSON string representation of the object
print(CreateRelationRequest201ResponseSpecifics.to_json())

# convert the object into a dict
create_relation_request201_response_specifics_dict = create_relation_request201_response_specifics_instance.to_dict()
# create an instance of CreateRelationRequest201ResponseSpecifics from a dict
create_relation_request201_response_specifics_from_dict = CreateRelationRequest201ResponseSpecifics.from_dict(create_relation_request201_response_specifics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


