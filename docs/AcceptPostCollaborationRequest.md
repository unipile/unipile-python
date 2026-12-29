# AcceptPostCollaborationRequest

The identity accepting the invitation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_id** | **str** | The ID of the administered page invited to collaborate. Omit to accept as the connected member. | [optional] 

## Example

```python
from unipile.models.accept_post_collaboration_request import AcceptPostCollaborationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AcceptPostCollaborationRequest from a JSON string
accept_post_collaboration_request_instance = AcceptPostCollaborationRequest.from_json(json)
# print the JSON string representation of the object
print(AcceptPostCollaborationRequest.to_json())

# convert the object into a dict
accept_post_collaboration_request_dict = accept_post_collaboration_request_instance.to_dict()
# create an instance of AcceptPostCollaborationRequest from a dict
accept_post_collaboration_request_from_dict = AcceptPostCollaborationRequest.from_dict(accept_post_collaboration_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


