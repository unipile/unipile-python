# SendWhatsappChannelMessageRequest

Message to publish in a WhatsApp channel. Quoting another message is not supported.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** | The textual content of first message to be sent. It&#39;s recommended not to use HTML or Markdown. To mention a chat participant, write &#x60;@&#x60; followed by their user ID, as found in &#x60;sender_id&#x60; or the chat attendees: it is replaced with their name and notifies them where the provider supports mentions. A provider may still deliver the mention as plain text. | 
**attachments** | [**List[MessageFile]**](MessageFile.md) | The list of attachments (uploaded files or a shared post or job) to be sent with the message. | [optional] 

## Example

```python
from unipile.models.send_whatsapp_channel_message_request import SendWhatsappChannelMessageRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SendWhatsappChannelMessageRequest from a JSON string
send_whatsapp_channel_message_request_instance = SendWhatsappChannelMessageRequest.from_json(json)
# print the JSON string representation of the object
print(SendWhatsappChannelMessageRequest.to_json())

# convert the object into a dict
send_whatsapp_channel_message_request_dict = send_whatsapp_channel_message_request_instance.to_dict()
# create an instance of SendWhatsappChannelMessageRequest from a dict
send_whatsapp_channel_message_request_from_dict = SendWhatsappChannelMessageRequest.from_dict(send_whatsapp_channel_message_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


