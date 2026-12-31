# unipile.PostsApi

All URIs are relative to *https://api.unipile.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_post_collaboration**](PostsApi.md#accept_post_collaboration) | **POST** /v2/{account_id}/posts/{post_id}/collaboration/accept | Accept a Post Collaboration Invitation
[**add_post_comment**](PostsApi.md#add_post_comment) | **POST** /v2/{account_id}/posts/{post_id}/comments | Add Comment to a Post
[**add_post_comment_reaction**](PostsApi.md#add_post_comment_reaction) | **POST** /v2/{account_id}/posts/{post_id}/comments/{comment_id}/reactions | Add Reaction to a Comment
[**add_post_reaction**](PostsApi.md#add_post_reaction) | **POST** /v2/{account_id}/posts/{post_id}/reactions | Add Reaction to a Post
[**create_group_post**](PostsApi.md#create_group_post) | **POST** /v2/{account_id}/groups/{group_id}/posts | Create a Post in a Group
[**create_post**](PostsApi.md#create_post) | **POST** /v2/{account_id}/posts | Create a Post
[**create_story**](PostsApi.md#create_story) | **POST** /v2/{account_id}/posts/stories | Create a Story
[**delete_post**](PostsApi.md#delete_post) | **DELETE** /v2/{account_id}/posts/{post_id} | Delete a Post
[**delete_post_comment**](PostsApi.md#delete_post_comment) | **DELETE** /v2/{account_id}/posts/{post_id}/comments/{comment_id} | Delete Comment from a Post
[**get_group_posts_list**](PostsApi.md#get_group_posts_list) | **GET** /v2/{account_id}/groups/{group_id}/posts | List all Group&#39;s Posts
[**get_post**](PostsApi.md#get_post) | **GET** /v2/{account_id}/posts/{post_id} | Get a Post
[**get_post_comment_reactions_list**](PostsApi.md#get_post_comment_reactions_list) | **GET** /v2/{account_id}/posts/{post_id}/comments/{comment_id}/reactions | List all Comment&#39;s Reactions
[**get_post_comment_replies_list**](PostsApi.md#get_post_comment_replies_list) | **GET** /v2/{account_id}/posts/{post_id}/comments/{comment_id}/replies | List all Comment&#39;s Replies
[**get_post_comments_list**](PostsApi.md#get_post_comments_list) | **GET** /v2/{account_id}/posts/{post_id}/comments | List all Post&#39;s Comments
[**get_post_reactions_list**](PostsApi.md#get_post_reactions_list) | **GET** /v2/{account_id}/posts/{post_id}/reactions | List all Post&#39;s Reactions
[**get_post_reposts_list**](PostsApi.md#get_post_reposts_list) | **GET** /v2/{account_id}/posts/{post_id}/reposts | List all Post&#39;s Reposts
[**get_posts_list**](PostsApi.md#get_posts_list) | **GET** /v2/{account_id}/users/{user_id}/posts | List all User&#39;s Posts
[**get_saved_posts_list**](PostsApi.md#get_saved_posts_list) | **GET** /v2/{account_id}/posts/saved | List Saved Posts
[**get_user_comments_list**](PostsApi.md#get_user_comments_list) | **GET** /v2/{account_id}/users/{user_id}/comments | List all User Comments
[**get_user_reactions_list**](PostsApi.md#get_user_reactions_list) | **GET** /v2/{account_id}/users/{user_id}/reactions | List all User Reactions
[**pin_post_comment**](PostsApi.md#pin_post_comment) | **POST** /v2/{account_id}/posts/{post_id}/comments/{comment_id}/pin | Pin a Comment
[**remove_post_comment_reaction**](PostsApi.md#remove_post_comment_reaction) | **DELETE** /v2/{account_id}/posts/{post_id}/comments/{comment_id}/reactions | Remove Reaction from a Comment
[**remove_post_reaction**](PostsApi.md#remove_post_reaction) | **DELETE** /v2/{account_id}/posts/{post_id}/reactions | Remove Reaction from a Post
[**reply_to_comment**](PostsApi.md#reply_to_comment) | **POST** /v2/{account_id}/posts/{post_id}/comments/{comment_id} | Reply to a Comment
[**resolve_post_draft**](PostsApi.md#resolve_post_draft) | **GET** /v2/{account_id}/posts/drafts/{draft_id} | Resolve a Post Draft
[**save_post**](PostsApi.md#save_post) | **POST** /v2/{account_id}/posts/{post_id}/save | Save a Post
[**unpin_post_comment**](PostsApi.md#unpin_post_comment) | **DELETE** /v2/{account_id}/posts/{post_id}/comments/{comment_id}/pin | Unpin a Comment
[**unsave_post**](PostsApi.md#unsave_post) | **POST** /v2/{account_id}/posts/{post_id}/unsave | Unsave a Post
[**update_post**](PostsApi.md#update_post) | **PATCH** /v2/{account_id}/posts/{post_id} | Update a Post
[**update_post_comment**](PostsApi.md#update_post_comment) | **PATCH** /v2/{account_id}/posts/{post_id}/comments/{comment_id} | Update a Comment


# **accept_post_collaboration**
> accept_post_collaboration(post_id, account_id, accept_post_collaboration_request=accept_post_collaboration_request)

Accept a Post Collaboration Invitation

Accepts a pending invitation. Send an empty object for the connected member or specify an administered company page. Acceptance makes the collaborator visible on the post. Currently supported on LinkedIn.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.accept_post_collaboration_request import AcceptPostCollaborationRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to retrieve.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    accept_post_collaboration_request = unipile.AcceptPostCollaborationRequest() # AcceptPostCollaborationRequest | The identity accepting the invitation. (optional)

    try:
        # Accept a Post Collaboration Invitation
        api_instance.accept_post_collaboration(post_id, account_id, accept_post_collaboration_request=accept_post_collaboration_request)
    except Exception as e:
        print("Exception when calling PostsApi->accept_post_collaboration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to retrieve.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **accept_post_collaboration_request** | [**AcceptPostCollaborationRequest**](AcceptPostCollaborationRequest.md)| The identity accepting the invitation. | [optional] 

### Return type

void (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The invitation was accepted. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_post_comment**
> AddPostComment201Response add_post_comment(post_id, account_id, add_post_comment_request)

Add Comment to a Post

Adds a comment to a post.
      LIMITATIONS: On Facebook, a comment takes one image; an animated GIF file is published as a still image.<br/><br/>Multipart supported, refer to <a href="https://developer.unipile.com/v2.0/reference/api-usage#sending-files">Sending Files</a>.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.add_post_comment201_response import AddPostComment201Response
from unipile.models.add_post_comment_request import AddPostCommentRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to add the comment to.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    add_post_comment_request = unipile.AddPostCommentRequest() # AddPostCommentRequest | 

    try:
        # Add Comment to a Post
        api_response = api_instance.add_post_comment(post_id, account_id, add_post_comment_request)
        print("The response of PostsApi->add_post_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->add_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to add the comment to.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **add_post_comment_request** | [**AddPostCommentRequest**](AddPostCommentRequest.md)|  | 

### Return type

[**AddPostComment201Response**](AddPostComment201Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_post_comment_reaction**
> AddPostCommentReaction200Response add_post_comment_reaction(post_id, comment_id, account_id, add_post_comment_reaction_request)

Add Reaction to a Comment

Adds a reaction to a comment on a post.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.add_post_comment_reaction200_response import AddPostCommentReaction200Response
from unipile.models.add_post_comment_reaction_request import AddPostCommentReactionRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to add the reaction to.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    add_post_comment_reaction_request = unipile.AddPostCommentReactionRequest() # AddPostCommentReactionRequest | 

    try:
        # Add Reaction to a Comment
        api_response = api_instance.add_post_comment_reaction(post_id, comment_id, account_id, add_post_comment_reaction_request)
        print("The response of PostsApi->add_post_comment_reaction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->add_post_comment_reaction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to add the reaction to. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **add_post_comment_reaction_request** | [**AddPostCommentReactionRequest**](AddPostCommentReactionRequest.md)|  | 

### Return type

[**AddPostCommentReaction200Response**](AddPostCommentReaction200Response.md)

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

# **add_post_reaction**
> AddPostReaction200Response add_post_reaction(post_id, account_id, add_post_reaction_request)

Add Reaction to a Post

Adds a reaction to a post.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.add_post_reaction200_response import AddPostReaction200Response
from unipile.models.add_post_reaction_request import AddPostReactionRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to add the reaction to.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    add_post_reaction_request = unipile.AddPostReactionRequest() # AddPostReactionRequest | 

    try:
        # Add Reaction to a Post
        api_response = api_instance.add_post_reaction(post_id, account_id, add_post_reaction_request)
        print("The response of PostsApi->add_post_reaction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->add_post_reaction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to add the reaction to.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **add_post_reaction_request** | [**AddPostReactionRequest**](AddPostReactionRequest.md)|  | 

### Return type

[**AddPostReaction200Response**](AddPostReaction200Response.md)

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

# **create_group_post**
> Post2 create_group_post(group_id, account_id, create_group_post_request)

Create a Post in a Group

Publishes a new post in a social group the account owner is a member of. The post is visible to whoever can see the group's posts.
      Returns HTTP 201 with the published post, or HTTP 202 with a draft when publication is not yet confirmed. Use <a href="https://developer.unipile.com/v2.0/reference/resolvepostdraft">Resolve a Post Draft</a> to resolve the draft before submitting the post again.
      LIMITATIONS: The post is published by the account owner: publishing as a company page is not supported. Available for Facebook and LinkedIn.
      <br/><br/>Multipart supported, refer to <a href="https://developer.unipile.com/v2.0/reference/api-usage#sending-files">Sending Files</a>.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.create_group_post_request import CreateGroupPostRequest
from unipile.models.post2 import Post2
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
    api_instance = unipile.PostsApi(api_client)
    group_id = 'group_id_example' # str | The ID of the social group. Use an ID returned by *Perform Groups Search*.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    create_group_post_request = unipile.CreateGroupPostRequest() # CreateGroupPostRequest | The post to publish in the social group.

    try:
        # Create a Post in a Group
        api_response = api_instance.create_group_post(group_id, account_id, create_group_post_request)
        print("The response of PostsApi->create_group_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->create_group_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**| The ID of the social group. Use an ID returned by *Perform Groups Search*. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **create_group_post_request** | [**CreateGroupPostRequest**](CreateGroupPostRequest.md)| The post to publish in the social group. | 

### Return type

[**Post2**](Post2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Default Response |  -  |
**202** | The resolved draft of a post that is either pending publication or has already been published. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_post**
> Post1 create_post(account_id, create_post_request)

Create a Post

Creates a new post. Attaching a web page with link_url, scheduling with scheduled_at, and inviting collaborators with collaborator_ids are currently supported on LinkedIn personal profiles. Returns HTTP 201 with the published post, or HTTP 202 with a draft when publication is scheduled or not yet confirmed. For scheduled posts, check the draft after the requested publication time. Use <a href="https://developer.unipile.com/v2.0/reference/resolvepostdraft">Resolve a Post Draft</a> to resolve the draft before submitting the post again. If HTTP 502 reports an unconfirmed publication without a post or draft ID, check the feed before resubmitting to avoid duplicates.<br/><br/>Multipart supported, refer to <a href="https://developer.unipile.com/v2.0/reference/api-usage#sending-files">Sending Files</a>.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.create_post_request import CreatePostRequest
from unipile.models.post1 import Post1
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
    api_instance = unipile.PostsApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    create_post_request = unipile.CreatePostRequest() # CreatePostRequest | 

    try:
        # Create a Post
        api_response = api_instance.create_post(account_id, create_post_request)
        print("The response of PostsApi->create_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->create_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **create_post_request** | [**CreatePostRequest**](CreatePostRequest.md)|  | 

### Return type

[**Post1**](Post1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Default Response |  -  |
**202** | The resolved draft of a post that is either pending publication or has already been published. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_story**
> CreateStory201Response create_story(account_id, create_story_request)

Create a Story

Creates a new story from a single image or video attachment (if supported by the provider).<br/><br/>Multipart supported, refer to <a href="https://developer.unipile.com/v2.0/reference/api-usage#sending-files">Sending Files</a>.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.create_story201_response import CreateStory201Response
from unipile.models.create_story_request import CreateStoryRequest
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
    api_instance = unipile.PostsApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    create_story_request = unipile.CreateStoryRequest() # CreateStoryRequest | 

    try:
        # Create a Story
        api_response = api_instance.create_story(account_id, create_story_request)
        print("The response of PostsApi->create_story:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->create_story: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **create_story_request** | [**CreateStoryRequest**](CreateStoryRequest.md)|  | 

### Return type

[**CreateStory201Response**](CreateStory201Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_post**
> delete_post(post_id, account_id)

Delete a Post

Deletes a post created by the owner of the account. Trying to delete a post created by another user will fail.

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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to delete.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Delete a Post
        api_instance.delete_post(post_id, account_id)
    except Exception as e:
        print("Exception when calling PostsApi->delete_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to delete.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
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
**204** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_post_comment**
> delete_post_comment(post_id, comment_id, account_id)

Delete Comment from a Post

Deletes a comment of the account's owner from a post. Trying to delete a comment from another user will fail.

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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to delete.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Delete Comment from a Post
        api_instance.delete_post_comment(post_id, comment_id, account_id)
    except Exception as e:
        print("Exception when calling PostsApi->delete_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to delete. | 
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
**204** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_posts_list**
> GetPostsList200Response get_group_posts_list(group_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all Group's Posts

Returns the posts published in a social group, newest first. Comment and react to them with the Posts methods.
      LIMITATIONS: The posts of a private group are returned to its members only: on Facebook, a non-member gets an empty list. On Facebook, each page holds a few posts whatever the `limit`: use `next_cursor` to get more. On LinkedIn, the comments of these posts are returned only once the account owner is a member. Available for Facebook and LinkedIn.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_posts_list200_response import GetPostsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    group_id = 'group_id_example' # str | The ID of the social group. Use an ID returned by *Perform Groups Search*.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all Group's Posts
        api_response = api_instance.get_group_posts_list(group_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_group_posts_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_group_posts_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **str**| The ID of the social group. Use an ID returned by *Perform Groups Search*. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetPostsList200Response**](GetPostsList200Response.md)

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

# **get_post**
> Post1 get_post(post_id, account_id)

Get a Post

Retrieves the specified post.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.post1 import Post1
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to retrieve.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Get a Post
        api_response = api_instance.get_post(post_id, account_id)
        print("The response of PostsApi->get_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to retrieve.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**Post1**](Post1.md)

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

# **get_post_comment_reactions_list**
> GetMessageReactionsList200Response get_post_comment_reactions_list(post_id, comment_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all Comment's Reactions

Returns the list of reactions made to a comment. Reaction counts are given with the Comment object. This is useful to show a detailed list of all reactions and their author.
      LIMITATIONS: On Facebook, each page holds at most 10 reactions: a higher `limit` returns 10. Use `next_cursor` to get more.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_message_reactions_list200_response import GetMessageReactionsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to retrieve reactions from.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all Comment's Reactions
        api_response = api_instance.get_post_comment_reactions_list(post_id, comment_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_post_comment_reactions_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_post_comment_reactions_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to retrieve reactions from. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetMessageReactionsList200Response**](GetMessageReactionsList200Response.md)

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

# **get_post_comment_replies_list**
> GetPostCommentsList200Response get_post_comment_replies_list(post_id, comment_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all Comment's Replies

Returns the list of replies to a comment. The replies are returned sorted by their creation date, with the most recent appearing first.
      LIMITATIONS: On Facebook, the page size is set by Facebook: each page holds up to 10 replies whatever the `limit`. Use `next_cursor` to get more.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_post_comments_list200_response import GetPostCommentsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to retrieve replies from.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all Comment's Replies
        api_response = api_instance.get_post_comment_replies_list(post_id, comment_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_post_comment_replies_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_post_comment_replies_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to retrieve replies from. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetPostCommentsList200Response**](GetPostCommentsList200Response.md)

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

# **get_post_comments_list**
> GetPostCommentsList200Response get_post_comments_list(post_id, account_id, offset=offset, cursor=cursor, limit=limit, sort_by=sort_by)

List all Post's Comments

Returns a list of post comments. The comments are returned sorted by their creation date, with the most recent appearing first.
      LIMITATIONS: On Facebook, the page size is set by Facebook: each page holds up to 10 comments whatever the `limit`. Use `next_cursor` to get more.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_post_comments_list200_response import GetPostCommentsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to retrieve comments from.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)
    sort_by = 'MOST_RECENT' # str | Sort criterion for the posts list: MOST_RECENT (most recent first) or MOST_RELEVANT (most relevant first). (optional) (default to 'MOST_RECENT')

    try:
        # List all Post's Comments
        api_response = api_instance.get_post_comments_list(post_id, account_id, offset=offset, cursor=cursor, limit=limit, sort_by=sort_by)
        print("The response of PostsApi->get_post_comments_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_post_comments_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to retrieve comments from.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]
 **sort_by** | **str**| Sort criterion for the posts list: MOST_RECENT (most recent first) or MOST_RELEVANT (most relevant first). | [optional] [default to &#39;MOST_RECENT&#39;]

### Return type

[**GetPostCommentsList200Response**](GetPostCommentsList200Response.md)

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

# **get_post_reactions_list**
> GetMessageReactionsList200Response get_post_reactions_list(post_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all Post's Reactions

Returns the list of reactions made to a post. Reaction counts are given with the Post object. This is useful to show a detailed list of all reactions and their author.
      LIMITATIONS: On Instagram, the list is always limited to a maximum of 100 reactions.
      On Facebook, each page holds at most 10 reactions: a higher `limit` returns 10. Use `next_cursor` to get more. Some posts (often from very large Pages) only show the account's friends among the people who reacted, so the list can be partial or empty while the post's reaction counters are not.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_message_reactions_list200_response import GetMessageReactionsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to retrieve reactions from.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all Post's Reactions
        api_response = api_instance.get_post_reactions_list(post_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_post_reactions_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_post_reactions_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to retrieve reactions from.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetMessageReactionsList200Response**](GetMessageReactionsList200Response.md)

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

# **get_post_reposts_list**
> GetPostsList200Response get_post_reposts_list(post_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all Post's Reposts

Returns the reposts of a post, each one as a Post of the user who reposted it: a repost without text of its own has `is_repost` set to `true` and names its user in `reposted_by`; a repost with text of its own is a post of that user quoting the post. Repost counts are given with the Post object.
      LIMITATIONS: Only available on LinkedIn. The list only holds the reposts the account can see.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_posts_list200_response import GetPostsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to retrieve reposts from.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all Post's Reposts
        api_response = api_instance.get_post_reposts_list(post_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_post_reposts_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_post_reposts_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to retrieve reposts from.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetPostsList200Response**](GetPostsList200Response.md)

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

# **get_posts_list**
> GetPostsList200Response get_posts_list(user_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all User's Posts

Returns a list of posts created or shared by a user. Use `me` as `user_id` to specify the owner of the connected account.
      On LinkedIn, the posts of a company page are listed with the page's numeric ID as `user_id` (its profile `id`, or the author `id` of its posts), not the ID of its messaging inbox (`COMPANY_<id>_PRIMARY`). A page the account administers returns its admin view, with analytics. A page without posts returns an empty list.
      LIMITATIONS: On Facebook, the page size is set by Facebook: each page holds up to 3 posts whatever the `limit`. Use `next_cursor` to get more.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_posts_list200_response import GetPostsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    user_id = 'user_id_example' # str | The ID of the User to retrieve posts from.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all User's Posts
        api_response = api_instance.get_posts_list(user_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_posts_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_posts_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**| The ID of the User to retrieve posts from. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetPostsList200Response**](GetPostsList200Response.md)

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

# **get_saved_posts_list**
> GetSavedPostsList200Response get_saved_posts_list(account_id, offset=offset, cursor=cursor, limit=limit)

List Saved Posts

Returns the posts saved by the account owner, as previews: use *Get a Post* for their counters, permissions and full attachments. Some providers do not support saved posts.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_saved_posts_list200_response import GetSavedPostsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List Saved Posts
        api_response = api_instance.get_saved_posts_list(account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_saved_posts_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_saved_posts_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetSavedPostsList200Response**](GetSavedPostsList200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of saved posts. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_user_comments_list**
> GetUserCommentsList200Response get_user_comments_list(user_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all User Comments

Returns the list of comments made by a user to posts. Use `me` as `user_id` to specify the owner of the connected account.
      LIMITATIONS: On Facebook, only the account itself (`me`) or one of its activated Pages can be listed, with at most 25 comments per page.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_user_comments_list200_response import GetUserCommentsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    user_id = 'user_id_example' # str | The ID of the User to retrieve the comments from.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all User Comments
        api_response = api_instance.get_user_comments_list(user_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_user_comments_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_user_comments_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**| The ID of the User to retrieve the comments from. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetUserCommentsList200Response**](GetUserCommentsList200Response.md)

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

# **get_user_reactions_list**
> GetUserReactionsList200Response get_user_reactions_list(user_id, account_id, offset=offset, cursor=cursor, limit=limit)

List all User Reactions

Returns the list of reactions made by a user to posts. Use `me` as `user_id` to specify the owner of the connected account.
      LIMITATIONS: On Facebook, only the account itself (`me`) or one of its activated Pages can be listed, with at most 25 reactions per page.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_user_reactions_list200_response import GetUserReactionsList200Response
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
    api_instance = unipile.PostsApi(api_client)
    user_id = 'user_id_example' # str | The ID of the User to retrieve the reactions from.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    offset = 56 # int | An offset used for pagination, if supported by the provider, else use `cursor`. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. If supported by the provider, use `next_cursor` given by the previous page of the list, else use `offset`. (optional)
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # List all User Reactions
        api_response = api_instance.get_user_reactions_list(user_id, account_id, offset=offset, cursor=cursor, limit=limit)
        print("The response of PostsApi->get_user_reactions_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->get_user_reactions_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**| The ID of the User to retrieve the reactions from. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **offset** | **int**| An offset used for pagination, if supported by the provider, else use &#x60;cursor&#x60;. | [optional] 
 **cursor** | **str**| A cursor used for pagination. If supported by the provider, use &#x60;next_cursor&#x60; given by the previous page of the list, else use &#x60;offset&#x60;. | [optional] 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**GetUserReactionsList200Response**](GetUserReactionsList200Response.md)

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

# **pin_post_comment**
> PinPostComment200Response pin_post_comment(post_id, comment_id, account_id)

Pin a Comment

Pins a comment at the top of the comments of a post owned by the account's owner.
      LIMITATIONS: Only on LinkedIn and Instagram, and only for comments of the account owner's own posts. On LinkedIn, a post holds a single pinned comment: pinning another one replaces it. On Instagram, the number of pinned comments per post is limited by Instagram.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.pin_post_comment200_response import PinPostComment200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to pin.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Pin a Comment
        api_response = api_instance.pin_post_comment(post_id, comment_id, account_id)
        print("The response of PostsApi->pin_post_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->pin_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to pin. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**PinPostComment200Response**](PinPostComment200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Result of pinning a comment on a post. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_post_comment_reaction**
> RemovePostCommentReaction200Response remove_post_comment_reaction(post_id, comment_id, account_id, remove_post_comment_reaction_request)

Remove Reaction from a Comment

Removes a reaction of the account's owner from a comment. Trying to remove a reaction from another user will fail.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.remove_post_comment_reaction200_response import RemovePostCommentReaction200Response
from unipile.models.remove_post_comment_reaction_request import RemovePostCommentReactionRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment where the reaction is.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    remove_post_comment_reaction_request = unipile.RemovePostCommentReactionRequest() # RemovePostCommentReactionRequest | 

    try:
        # Remove Reaction from a Comment
        api_response = api_instance.remove_post_comment_reaction(post_id, comment_id, account_id, remove_post_comment_reaction_request)
        print("The response of PostsApi->remove_post_comment_reaction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->remove_post_comment_reaction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment where the reaction is. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **remove_post_comment_reaction_request** | [**RemovePostCommentReactionRequest**](RemovePostCommentReactionRequest.md)|  | 

### Return type

[**RemovePostCommentReaction200Response**](RemovePostCommentReaction200Response.md)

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

# **remove_post_reaction**
> RemovePostReaction200Response remove_post_reaction(post_id, account_id, remove_post_reaction_request)

Remove Reaction from a Post

Removes a reaction from a post.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.remove_post_reaction200_response import RemovePostReaction200Response
from unipile.models.remove_post_reaction_request import RemovePostReactionRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the reaction is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    remove_post_reaction_request = unipile.RemovePostReactionRequest() # RemovePostReactionRequest | 

    try:
        # Remove Reaction from a Post
        api_response = api_instance.remove_post_reaction(post_id, account_id, remove_post_reaction_request)
        print("The response of PostsApi->remove_post_reaction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->remove_post_reaction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the reaction is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **remove_post_reaction_request** | [**RemovePostReactionRequest**](RemovePostReactionRequest.md)|  | 

### Return type

[**RemovePostReaction200Response**](RemovePostReaction200Response.md)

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

# **reply_to_comment**
> AddPostComment201Response reply_to_comment(post_id, comment_id, account_id, add_post_comment_request)

Reply to a Comment

Replies to a particular comment.
      LIMITATIONS: On Facebook, a comment takes one image; an animated GIF file is published as a still image.<br/><br/>Multipart supported, refer to <a href="https://developer.unipile.com/v2.0/reference/api-usage#sending-files">Sending Files</a>.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.add_post_comment201_response import AddPostComment201Response
from unipile.models.add_post_comment_request import AddPostCommentRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to add the comment to.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to reply to.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    add_post_comment_request = unipile.AddPostCommentRequest() # AddPostCommentRequest | 

    try:
        # Reply to a Comment
        api_response = api_instance.reply_to_comment(post_id, comment_id, account_id, add_post_comment_request)
        print("The response of PostsApi->reply_to_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->reply_to_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to add the comment to.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to reply to. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **add_post_comment_request** | [**AddPostCommentRequest**](AddPostCommentRequest.md)|  | 

### Return type

[**AddPostComment201Response**](AddPostComment201Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Default Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resolve_post_draft**
> CreatePost202Response resolve_post_draft(draft_id, account_id)

Resolve a Post Draft

Checks publication once for a draft returned when creating a post. Returns HTTP 200 with a PostDraft containing the published post, HTTP 202 when publication is not yet confirmed, or HTTP 404 if the draft is not found. Currently supported on LinkedIn.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.create_post202_response import CreatePost202Response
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
    api_instance = unipile.PostsApi(api_client)
    draft_id = 'draft_id_example' # str | The draft_id returned when creating a post.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Resolve a Post Draft
        api_response = api_instance.resolve_post_draft(draft_id, account_id)
        print("The response of PostsApi->resolve_post_draft:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->resolve_post_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **draft_id** | **str**| The draft_id returned when creating a post. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**CreatePost202Response**](CreatePost202Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The resolved draft of a post that is either pending publication or has already been published. |  -  |
**202** | The resolved draft of a post that is either pending publication or has already been published. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **save_post**
> SavePost200Response save_post(post_id, account_id)

Save a Post

Adds a post to the saved posts of the account owner. Some providers do not support saved posts.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.save_post200_response import SavePost200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to save.<br>Use IDs from *List Saved Posts*, *Get a Post* or *List all User's Posts* methods responses. An ID from another source may be rejected: retrieve the post with *Get a Post* first and use the ID it returns.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Save a Post
        api_response = api_instance.save_post(post_id, account_id)
        print("The response of PostsApi->save_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->save_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to save.&lt;br&gt;Use IDs from *List Saved Posts*, *Get a Post* or *List all User&#39;s Posts* methods responses. An ID from another source may be rejected: retrieve the post with *Get a Post* first and use the ID it returns. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**SavePost200Response**](SavePost200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Confirms the post has been saved. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unpin_post_comment**
> UnpinPostComment200Response unpin_post_comment(post_id, comment_id, account_id)

Unpin a Comment

Unpins a comment from a post owned by the account's owner.
      LIMITATIONS: Only on LinkedIn and Instagram, with the same restrictions as pinning a comment.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.unpin_post_comment200_response import UnpinPostComment200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to unpin.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Unpin a Comment
        api_response = api_instance.unpin_post_comment(post_id, comment_id, account_id)
        print("The response of PostsApi->unpin_post_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->unpin_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to unpin. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**UnpinPostComment200Response**](UnpinPostComment200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Result of unpinning a comment from a post. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unsave_post**
> UnsavePost200Response unsave_post(post_id, account_id)

Unsave a Post

Removes a post from the saved posts of the account owner. Some providers also remove it from the collections it was saved to, and some do not support saved posts.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.unsave_post200_response import UnsavePost200Response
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to unsave.<br>Use IDs from *List Saved Posts*, *Get a Post* or *List all User's Posts* methods responses. An ID from another source may be rejected: retrieve the post with *Get a Post* first and use the ID it returns.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Unsave a Post
        api_response = api_instance.unsave_post(post_id, account_id)
        print("The response of PostsApi->unsave_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->unsave_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to unsave.&lt;br&gt;Use IDs from *List Saved Posts*, *Get a Post* or *List all User&#39;s Posts* methods responses. An ID from another source may be rejected: retrieve the post with *Get a Post* first and use the ID it returns. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**UnsavePost200Response**](UnsavePost200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Confirms the post has been unsaved. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_post**
> Post2 update_post(post_id, account_id, update_post_request=update_post_request)

Update a Post

Updates an existing post.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.post2 import Post2
from unipile.models.update_post_request import UpdatePostRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post to update.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    update_post_request = unipile.UpdatePostRequest() # UpdatePostRequest |  (optional)

    try:
        # Update a Post
        api_response = api_instance.update_post(post_id, account_id, update_post_request=update_post_request)
        print("The response of PostsApi->update_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->update_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post to update.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **update_post_request** | [**UpdatePostRequest**](UpdatePostRequest.md)|  | [optional] 

### Return type

[**Post2**](Post2.md)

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

# **update_post_comment**
> AddPostComment201Response update_post_comment(post_id, comment_id, account_id, update_post_comment_request)

Update a Comment

Updates an existing comment.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.add_post_comment201_response import AddPostComment201Response
from unipile.models.update_post_comment_request import UpdatePostCommentRequest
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
    api_instance = unipile.PostsApi(api_client)
    post_id = 'post_id_example' # str | The ID of the Post where the comment is.<br>Use IDs from *Get a Post*, *Create a Post* or *List all User's Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post's permissions. Some providers may allow native Post IDs, please refer to Posts integration guides.
    comment_id = 'comment_id_example' # str | The ID of the Comment to update.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    update_post_comment_request = unipile.UpdatePostCommentRequest() # UpdatePostCommentRequest | 

    try:
        # Update a Comment
        api_response = api_instance.update_post_comment(post_id, comment_id, account_id, update_post_comment_request)
        print("The response of PostsApi->update_post_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PostsApi->update_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_id** | **str**| The ID of the Post where the comment is.&lt;br&gt;Use IDs from *Get a Post*, *Create a Post* or *List all User&#39;s Posts* methods responses. IDs from LinkedIn Classic post search responses can also be used directly. Use the returned ID unchanged; access and available actions still depend on the post&#39;s permissions. Some providers may allow native Post IDs, please refer to Posts integration guides. | 
 **comment_id** | **str**| The ID of the Comment to update. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **update_post_comment_request** | [**UpdatePostCommentRequest**](UpdatePostCommentRequest.md)|  | 

### Return type

[**AddPostComment201Response**](AddPostComment201Response.md)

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

