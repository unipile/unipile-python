# unipile.ArticlesApi

All URIs are relative to *https://api.unipile.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_article**](ArticlesApi.md#create_article) | **POST** /v2/{account_id}/articles | Create an Article
[**delete_article**](ArticlesApi.md#delete_article) | **DELETE** /v2/{account_id}/articles/{article_id} | Delete an Article
[**get_article**](ArticlesApi.md#get_article) | **GET** /v2/{account_id}/articles/{article_id} | Get an Article
[**publish_article**](ArticlesApi.md#publish_article) | **POST** /v2/{account_id}/articles/{article_id}/publish | Publish an Article


# **create_article**
> CreateArticle201Response create_article(account_id, create_article_request)

Create an Article

Creates a native article and publishes it, or saves it as a draft. Currently supported on LinkedIn.
      Use <a href="https://developer.unipile.com/v2.0/reference/publisharticle">Publish an Article</a> to publish a draft later.<br/><br/>
      <strong>LinkedIn article formatting</strong><br/>
      LinkedIn supports paragraphs, two heading levels, bulleted and numbered lists, quotes, code blocks, bold, italic, links, horizontal rules, and uploaded images with optional alt text, links, and captions. Unsupported elements are reduced to their text. To mention a member, set <code>data-mention</code> on an anchor to the member ID returned by the Users API. Remote image URLs are unsupported. The HTML parser accepts up to 5,000 tags and 100 levels of nesting. Close tag delimiters, quoted attributes, and comments. Missing end tags are closed automatically.<br/><br/>
      If publication is uncertain after saving the draft, the error includes the article ID and, when available, the post ID. Use the returned article ID to resume publication instead of creating a new article.<br/><br/>Multipart supported, refer to <a href="https://developer.unipile.com/v2.0/reference/api-usage#sending-files">Sending Files</a>.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.create_article201_response import CreateArticle201Response
from unipile.models.create_article_request import CreateArticleRequest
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
    api_instance = unipile.ArticlesApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    create_article_request = unipile.CreateArticleRequest() # CreateArticleRequest | The article to create.

    try:
        # Create an Article
        api_response = api_instance.create_article(account_id, create_article_request)
        print("The response of ArticlesApi->create_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->create_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **create_article_request** | [**CreateArticleRequest**](CreateArticleRequest.md)| The article to create. | 

### Return type

[**CreateArticle201Response**](CreateArticle201Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | A native article on the account provider. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_article**
> delete_article(article_id, account_id)

Delete an Article

Deletes an article. Currently supported on LinkedIn, where deletion also removes the post that shares it.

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
    api_instance = unipile.ArticlesApi(api_client)
    article_id = 'article_id_example' # str | The ID of the article.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Delete an Article
        api_instance.delete_article(article_id, account_id)
    except Exception as e:
        print("Exception when calling ArticlesApi->delete_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**| The ID of the article. | 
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

# **get_article**
> GetArticle200Response get_article(article_id, account_id)

Get an Article

Retrieves article metadata for the connected account or an organization it administers. Currently supported on LinkedIn.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_article200_response import GetArticle200Response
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
    api_instance = unipile.ArticlesApi(api_client)
    article_id = 'article_id_example' # str | The ID of the article.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.

    try:
        # Get an Article
        api_response = api_instance.get_article(article_id, account_id)
        print("The response of ArticlesApi->get_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**| The ID of the article. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 

### Return type

[**GetArticle200Response**](GetArticle200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A native article on the account provider. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **publish_article**
> GetArticle200Response publish_article(article_id, account_id, publish_article_request=publish_article_request)

Publish an Article

Publishes the draft as its author. Currently supported on LinkedIn, where publishing shares it in a post. Retrying a draft with the same connected account after a confirmed share resumes publication using its existing post. A retry returns HTTP 409 if the share is in progress or its outcome is uncertain.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.get_article200_response import GetArticle200Response
from unipile.models.publish_article_request import PublishArticleRequest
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
    api_instance = unipile.ArticlesApi(api_client)
    article_id = 'article_id_example' # str | The ID of the article.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    publish_article_request = unipile.PublishArticleRequest() # PublishArticleRequest | The publication of a draft article. (optional)

    try:
        # Publish an Article
        api_response = api_instance.publish_article(article_id, account_id, publish_article_request=publish_article_request)
        print("The response of ArticlesApi->publish_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->publish_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **str**| The ID of the article. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **publish_article_request** | [**PublishArticleRequest**](PublishArticleRequest.md)| The publication of a draft article. | [optional] 

### Return type

[**GetArticle200Response**](GetArticle200Response.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A native article on the account provider. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

