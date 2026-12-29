# unipile.WhatsAppApi

All URIs are relative to *https://api.unipile.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_whatsapp_channel**](WhatsAppApi.md#get_whatsapp_channel) | **GET** /v2/{account_id}/whatsapp/channels/{channel_id} | Get a WhatsApp Channel
[**get_whatsapp_channel_message**](WhatsAppApi.md#get_whatsapp_channel_message) | **GET** /v2/{account_id}/whatsapp/channels/{channel_id}/messages/{message_id} | Get a WhatsApp Channel Message
[**get_whatsapp_channel_messages_list**](WhatsAppApi.md#get_whatsapp_channel_messages_list) | **GET** /v2/{account_id}/whatsapp/channels/{channel_id}/messages | List WhatsApp Channel Messages
[**get_whatsapp_channels_list**](WhatsAppApi.md#get_whatsapp_channels_list) | **GET** /v2/{account_id}/whatsapp/channels | List WhatsApp Channels
[**get_whatsapp_message_attachment_from_cdn**](WhatsAppApi.md#get_whatsapp_message_attachment_from_cdn) | **GET** /v2/{account_id}/whatsapp/chats/{chat_id}/messages/{message_id}/attachments/{attachment_id} | Get an Attachment from CDN
[**send_whatsapp_channel_message**](WhatsAppApi.md#send_whatsapp_channel_message) | **POST** /v2/{account_id}/whatsapp/channels/{channel_id}/messages/send | Send a WhatsApp Channel Message


# **get_whatsapp_channel**
> GetWhatsappChannelsList200ResponseDataInner get_whatsapp_channel(channel_id, account_id)

Get a WhatsApp Channel

Returns a channel known to the account and whether the account can publish messages.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_whatsapp_channels_list200_response_data_inner import GetWhatsappChannelsList200ResponseDataInner
from unipile.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.unipile.com
# See configuration.py for a list of all supported configuration parameters.
configuration = unipile.Configuration(
    host = "https://api.unipile.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKey
configuration.api_key['apiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with unipile.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = unipile.WhatsAppApi(api_client)
    channel_id = 'channel_id_example' # str | The WhatsApp channel ID returned by List WhatsApp Channels.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Get a WhatsApp Channel
        api_response = api_instance.get_whatsapp_channel(channel_id, account_id)
        print("The response of WhatsAppApi->get_whatsapp_channel:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WhatsAppApi->get_whatsapp_channel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**| The WhatsApp channel ID returned by List WhatsApp Channels. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**GetWhatsappChannelsList200ResponseDataInner**](GetWhatsappChannelsList200ResponseDataInner.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A WhatsApp channel followed or administered by the account. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_whatsapp_channel_message**
> Message2 get_whatsapp_channel_message(channel_id, message_id, account_id)

Get a WhatsApp Channel Message

Returns a stored message from this channel. Its chat_id is the channel ID.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.message2 import Message2
from unipile.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.unipile.com
# See configuration.py for a list of all supported configuration parameters.
configuration = unipile.Configuration(
    host = "https://api.unipile.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKey
configuration.api_key['apiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with unipile.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = unipile.WhatsAppApi(api_client)
    channel_id = 'channel_id_example' # str | The WhatsApp channel ID returned by List WhatsApp Channels.
    message_id = 'message_id_example' # str | The ID of the Message to retrieve.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Get a WhatsApp Channel Message
        api_response = api_instance.get_whatsapp_channel_message(channel_id, message_id, account_id)
        print("The response of WhatsAppApi->get_whatsapp_channel_message:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WhatsAppApi->get_whatsapp_channel_message: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**| The WhatsApp channel ID returned by List WhatsApp Channels. | 
 **message_id** | **str**| The ID of the Message to retrieve. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**Message2**](Message2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_whatsapp_channel_messages_list**
> GetWhatsappChannelMessagesList200Response get_whatsapp_channel_messages_list(channel_id, account_id, before=before, after=after, user_id=user_id, offset=offset, cursor=cursor, limit=limit)

List WhatsApp Channel Messages

Returns messages newest first. Each message uses the channel ID as chat_id. WhatsApp history retrieval is limited to five pages of 100 messages per date range. Stored messages are returned when retrieval is limited or unavailable.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_whatsapp_channel_messages_list200_response import GetWhatsappChannelMessagesList200Response
from unipile.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.unipile.com
# See configuration.py for a list of all supported configuration parameters.
configuration = unipile.Configuration(
    host = "https://api.unipile.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKey
configuration.api_key['apiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with unipile.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = unipile.WhatsAppApi(api_client)
    channel_id = 'channel_id_example' # str | The WhatsApp channel ID returned by List WhatsApp Channels.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    before = '2013-10-20T19:20:30+01:00' # datetime | Filter to only return messages sent before the given timestamp (exclusive). Must use a supported date-time format. See [supported date formats](https://developer.unipile.com/v2.0/reference/api-usage#dates). (optional)
    after = '2013-10-20T19:20:30+01:00' # datetime | Filter to only return messages sent after the given timestamp (exclusive). Must use a supported date-time format. See [supported date formats](https://developer.unipile.com/v2.0/reference/api-usage#dates). (optional)
    user_id = 'user_id_example' # str | Filter to only return messages sent by the given User. (optional)
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List WhatsApp Channel Messages
        api_response = api_instance.get_whatsapp_channel_messages_list(channel_id, account_id, before=before, after=after, user_id=user_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of WhatsAppApi->get_whatsapp_channel_messages_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WhatsAppApi->get_whatsapp_channel_messages_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**| The WhatsApp channel ID returned by List WhatsApp Channels. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **before** | **datetime**| Filter to only return messages sent before the given timestamp (exclusive). Must use a supported date-time format. See [supported date formats](https://developer.unipile.com/v2.0/reference/api-usage#dates). | [optional] 
 **after** | **datetime**| Filter to only return messages sent after the given timestamp (exclusive). Must use a supported date-time format. See [supported date formats](https://developer.unipile.com/v2.0/reference/api-usage#dates). | [optional] 
 **user_id** | **str**| Filter to only return messages sent by the given User. | [optional] 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetWhatsappChannelMessagesList200Response**](GetWhatsappChannelMessagesList200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_whatsapp_channels_list**
> GetWhatsappChannelsList200Response get_whatsapp_channels_list(account_id, offset=offset, cursor=cursor, limit=limit)

List WhatsApp Channels

Lists channels the account follows or administers, separately from its chats. Channels appear after synchronization.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_whatsapp_channels_list200_response import GetWhatsappChannelsList200Response
from unipile.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.unipile.com
# See configuration.py for a list of all supported configuration parameters.
configuration = unipile.Configuration(
    host = "https://api.unipile.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKey
configuration.api_key['apiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with unipile.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = unipile.WhatsAppApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List WhatsApp Channels
        api_response = api_instance.get_whatsapp_channels_list(account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of WhatsAppApi->get_whatsapp_channels_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WhatsAppApi->get_whatsapp_channels_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetWhatsappChannelsList200Response**](GetWhatsappChannelsList200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of WhatsApp channels. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_whatsapp_message_attachment_from_cdn**
> get_whatsapp_message_attachment_from_cdn(chat_id, message_id, attachment_id, account_id)

Get an Attachment from CDN

Downloads a WhatsApp message attachment without requesting a re-upload from the linked phone.

Use this endpoint when fetching historical media in bulk. If WhatsApp's CDN no longer serves a media file, this endpoint returns HTTP 410 (`provider/gone`). Use the standard attachment endpoint when you want Unipile to request a re-upload, which can notify the linked phone.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.unipile.com
# See configuration.py for a list of all supported configuration parameters.
configuration = unipile.Configuration(
    host = "https://api.unipile.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKey
configuration.api_key['apiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with unipile.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = unipile.WhatsAppApi(api_client)
    chat_id = 'chat_id_example' # str | The ID of the Chat where the parent message of the attachment is.
    message_id = 'message_id_example' # str | The ID of the Message where the attachment is.
    attachment_id = 'attachment_id_example' # str | The ID of the Attachment to retrieve.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Get an Attachment from CDN
        api_instance.get_whatsapp_message_attachment_from_cdn(chat_id, message_id, attachment_id, account_id)
    except Exception as e:
        print("Exception when calling WhatsAppApi->get_whatsapp_message_attachment_from_cdn: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chat_id** | **str**| The ID of the Chat where the parent message of the attachment is. | 
 **message_id** | **str**| The ID of the Message where the attachment is. | 
 **attachment_id** | **str**| The ID of the Attachment to retrieve. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

void (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **send_whatsapp_channel_message**
> SendMessage200Response send_whatsapp_channel_message(channel_id, account_id, send_whatsapp_channel_message_request)

Send a WhatsApp Channel Message

Publishes a message as the channel owner or administrator. Requires can_publish. Supports JSON and multipart uploads.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.send_message200_response import SendMessage200Response
from unipile.models.send_whatsapp_channel_message_request import SendWhatsappChannelMessageRequest
from unipile.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.unipile.com
# See configuration.py for a list of all supported configuration parameters.
configuration = unipile.Configuration(
    host = "https://api.unipile.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKey
configuration.api_key['apiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with unipile.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = unipile.WhatsAppApi(api_client)
    channel_id = 'channel_id_example' # str | The WhatsApp channel ID returned by List WhatsApp Channels.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    send_whatsapp_channel_message_request = unipile.SendWhatsappChannelMessageRequest() # SendWhatsappChannelMessageRequest | Message to publish in a WhatsApp channel. Quoting another message is not supported.

    try:
        # Send a WhatsApp Channel Message
        api_response = api_instance.send_whatsapp_channel_message(channel_id, account_id, send_whatsapp_channel_message_request)
        print("The response of WhatsAppApi->send_whatsapp_channel_message:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WhatsAppApi->send_whatsapp_channel_message: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_id** | **str**| The WhatsApp channel ID returned by List WhatsApp Channels. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **send_whatsapp_channel_message_request** | [**SendWhatsappChannelMessageRequest**](SendWhatsappChannelMessageRequest.md)| Message to publish in a WhatsApp channel. Quoting another message is not supported. | 

### Return type

[**SendMessage200Response**](SendMessage200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

