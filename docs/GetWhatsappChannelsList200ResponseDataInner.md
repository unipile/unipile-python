# GetWhatsappChannelsList200ResponseDataInner

A WhatsApp channel followed or administered by the account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**object** | **str** | Identifies a WhatsApp channel. | 
**id** | **str** | The WhatsApp channel ID returned by List WhatsApp Channels. | 
**name** | **str** | The channel name, when available. | [optional] 
**description** | **str** | The channel description, when available. | [optional] 
**can_publish** | **bool** | Whether the account is known to have permission to publish messages in this channel. | 

## Example

```python
from unipile.models.get_whatsapp_channels_list200_response_data_inner import GetWhatsappChannelsList200ResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetWhatsappChannelsList200ResponseDataInner from a JSON string
get_whatsapp_channels_list200_response_data_inner_instance = GetWhatsappChannelsList200ResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(GetWhatsappChannelsList200ResponseDataInner.to_json())

# convert the object into a dict
get_whatsapp_channels_list200_response_data_inner_dict = get_whatsapp_channels_list200_response_data_inner_instance.to_dict()
# create an instance of GetWhatsappChannelsList200ResponseDataInner from a dict
get_whatsapp_channels_list200_response_data_inner_from_dict = GetWhatsappChannelsList200ResponseDataInner.from_dict(get_whatsapp_channels_list200_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


