# unipile.InstagramApi

All URIs are relative to *https://api.unipile.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**perform_instagram_people_search**](InstagramApi.md#perform_instagram_people_search) | **POST** /v2/{account_id}/instagram/search/people | Perform People Search
[**perform_instagram_posts_search**](InstagramApi.md#perform_instagram_posts_search) | **POST** /v2/{account_id}/instagram/search/posts | Perform Posts Search
[**search_instagram_hashtags**](InstagramApi.md#search_instagram_hashtags) | **GET** /v2/{account_id}/instagram/search/hashtags | Search Hashtags
[**search_locations**](InstagramApi.md#search_locations) | **GET** /v2/{account_id}/instagram/search/locations | Search locations


# **perform_instagram_people_search**
> PeopleSearchResults perform_instagram_people_search(account_id, perform_instagram_people_search_request, limit=limit)

Perform People Search

Returns the accounts matching the given keywords, as Instagram suggests them to the account.
      LIMITATIONS: Results come on a single page, without `next_cursor`.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.people_search_results import PeopleSearchResults
from unipile.models.perform_instagram_people_search_request import PerformInstagramPeopleSearchRequest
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
    api_instance = unipile.InstagramApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    perform_instagram_people_search_request = unipile.PerformInstagramPeopleSearchRequest() # PerformInstagramPeopleSearchRequest | The accounts search request.
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # Perform People Search
        api_response = api_instance.perform_instagram_people_search(account_id, perform_instagram_people_search_request, limit=limit)
        print("The response of InstagramApi->perform_instagram_people_search:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InstagramApi->perform_instagram_people_search: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **perform_instagram_people_search_request** | [**PerformInstagramPeopleSearchRequest**](PerformInstagramPeopleSearchRequest.md)| The accounts search request. | 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**PeopleSearchResults**](PeopleSearchResults.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The people found, as users. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **perform_instagram_posts_search**
> PerformPostsSearch200Response perform_instagram_posts_search(account_id, perform_instagram_posts_search_request, cursor=cursor)

Perform Posts Search

Returns the posts matching a word or a hashtag, as Instagram's top results for the account. Send the same body with `cursor` to get the next pages.
      LIMITATIONS: Instagram sets the page size, usually 24 posts. Results are ranked by relevance only. `permissions.can_share` and `permissions.can_react` are always `true`, and `user_reacted` is `false` unless Instagram tells otherwise.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.perform_instagram_posts_search_request import PerformInstagramPostsSearchRequest
from unipile.models.perform_posts_search200_response import PerformPostsSearch200Response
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
    api_instance = unipile.InstagramApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    perform_instagram_posts_search_request = unipile.PerformInstagramPostsSearchRequest() # PerformInstagramPostsSearchRequest | The posts search request.
    cursor = 'cursor_example' # str | A cursor used for pagination. Use `next_cursor` given by the previous page of the list. (optional)

    try:
        # Perform Posts Search
        api_response = api_instance.perform_instagram_posts_search(account_id, perform_instagram_posts_search_request, cursor=cursor)
        print("The response of InstagramApi->perform_instagram_posts_search:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InstagramApi->perform_instagram_posts_search: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **perform_instagram_posts_search_request** | [**PerformInstagramPostsSearchRequest**](PerformInstagramPostsSearchRequest.md)| The posts search request. | 
 **cursor** | **str**| A cursor used for pagination. Use &#x60;next_cursor&#x60; given by the previous page of the list. | [optional] 

### Return type

[**PerformPostsSearch200Response**](PerformPostsSearch200Response.md)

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

# **search_instagram_hashtags**
> InstagramHashtagsList search_instagram_hashtags(keywords, account_id, limit=limit)

Search Hashtags

Returns the hashtags Instagram suggests for the given keywords. Give a hashtag's `name` as the `keywords` of the posts search.
      LIMITATIONS: Up to 10 hashtags, on a single page.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.instagram_hashtags_list import InstagramHashtagsList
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
    api_instance = unipile.InstagramApi(api_client)
    keywords = 'travel' # str | The beginning of the hashtags to search for, with or without `#`.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    limit = 10 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 10)

    try:
        # Search Hashtags
        api_response = api_instance.search_instagram_hashtags(keywords, account_id, limit=limit)
        print("The response of InstagramApi->search_instagram_hashtags:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InstagramApi->search_instagram_hashtags: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keywords** | **str**| The beginning of the hashtags to search for, with or without &#x60;#&#x60;. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 10]

### Return type

[**InstagramHashtagsList**](InstagramHashtagsList.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The hashtags found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_locations**
> List[SearchLocations200ResponseInner] search_locations(account_id, latitude=latitude, longitude=longitude, search_query=search_query)

Search locations

Return a list of Instagram locations. Use `latitude` and `longitude` to orient search query results by influencing their relevance ranking. When a search query is performed, locations that are considered most relevant in relation to the provided geographic coordinates are prioritized in the results. This can be used to tag a Post with a location.

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.search_locations200_response_inner import SearchLocations200ResponseInner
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
    api_instance = unipile.InstagramApi(api_client)
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    latitude = 48.8566 # float | The latitude coordinate to orient search query results by influencing their relevance ranking. (optional)
    longitude = 2.3522 # float | The longitude coordinate to orient search query results by influencing their relevance ranking. (optional)
    search_query = 'Paris' # str | The search query to filter locations by name. (optional)

    try:
        # Search locations
        api_response = api_instance.search_locations(account_id, latitude=latitude, longitude=longitude, search_query=search_query)
        print("The response of InstagramApi->search_locations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InstagramApi->search_locations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **latitude** | **float**| The latitude coordinate to orient search query results by influencing their relevance ranking. | [optional] 
 **longitude** | **float**| The longitude coordinate to orient search query results by influencing their relevance ranking. | [optional] 
 **search_query** | **str**| The search query to filter locations by name. | [optional] 

### Return type

[**List[SearchLocations200ResponseInner]**](SearchLocations200ResponseInner.md)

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

