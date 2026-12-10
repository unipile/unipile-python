# unipile.InstagramApi

All URIs are relative to *https://api.unipile.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**explore_instagram_posts_and_reels**](InstagramApi.md#explore_instagram_posts_and_reels) | **GET** /v2/{account_id}/instagram/search/posts | Explore Posts &amp; Reels
[**search_instagram_hashtags**](InstagramApi.md#search_instagram_hashtags) | **GET** /v2/{account_id}/instagram/search/hashtags | Search Hashtags
[**search_instagram_users**](InstagramApi.md#search_instagram_users) | **GET** /v2/{account_id}/instagram/search/people | Search Users
[**search_locations**](InstagramApi.md#search_locations) | **GET** /v2/{account_id}/instagram/search/locations | Search locations


# **explore_instagram_posts_and_reels**
> PerformFacebookPostsSearch200Response explore_instagram_posts_and_reels(account_id, search_keyword=search_keyword, cursor=cursor)

Explore Posts & Reels

Returns personalized posts and reels corresponding to Instagram's "For You" tab for the connected account. Omit `search_keyword` to browse the account's Explore recommendations, or provide a word or hashtag to request matching results personalized for that account. Give `next_cursor` alone as `cursor` to get the next pages.
      LIMITATIONS: Instagram does not provide a complete, exhaustive search endpoint. Results depend on the connected account and may omit matching posts or reels. Instagram sets the page size; keyword searches usually return 24 posts. Keyword results are ranked by relevance. `permissions.can_share` and `permissions.can_react` are always `true`, and `user_reacted` is `false` unless Instagram tells otherwise.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.perform_facebook_posts_search200_response import PerformFacebookPostsSearch200Response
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
    search_keyword = '#travel' # str | A word, or a hashtag starting with `#`, to request personalized posts and reels for the connected account. Omit to browse its Explore recommendations (the \"For You\" tab). When `cursor` is provided, its original search is continued. (optional)
    cursor = 'cursor_example' # str | A cursor used for pagination. Use `next_cursor` given by the previous page of the list. (optional)

    try:
        # Explore Posts & Reels
        api_response = api_instance.explore_instagram_posts_and_reels(account_id, search_keyword=search_keyword, cursor=cursor)
        print("The response of InstagramApi->explore_instagram_posts_and_reels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InstagramApi->explore_instagram_posts_and_reels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **search_keyword** | **str**| A word, or a hashtag starting with &#x60;#&#x60;, to request personalized posts and reels for the connected account. Omit to browse its Explore recommendations (the \&quot;For You\&quot; tab). When &#x60;cursor&#x60; is provided, its original search is continued. | [optional] 
 **cursor** | **str**| A cursor used for pagination. Use &#x60;next_cursor&#x60; given by the previous page of the list. | [optional] 

### Return type

[**PerformFacebookPostsSearch200Response**](PerformFacebookPostsSearch200Response.md)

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

# **search_instagram_hashtags**
> InstagramHashtagsList search_instagram_hashtags(keywords, account_id, limit=limit)

Search Hashtags

Returns a personalized list of hashtag suggestions for the given keywords, as Instagram's search box does while typing. These are suggestions selected and ranked for the connected account, rather than complete search results. Give a hashtag's `name` as the `search_keyword` of Explore Posts & Reels.
      LIMITATIONS: Instagram does not provide a complete, exhaustive search endpoint. Matching hashtags may be missing, and suggestions can differ between connected accounts. Up to 10 hashtags, on a single page.
      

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
    keywords = 'travel' # str | The beginning of the hashtags to suggest, with or without `#`. Suggestions are personalized for the connected account.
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
 **keywords** | **str**| The beginning of the hashtags to suggest, with or without &#x60;#&#x60;. Suggestions are personalized for the connected account. | 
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
**200** | The hashtags suggested for the connected account. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_instagram_users**
> PeopleSearchResults search_instagram_users(keywords, account_id, limit=limit)

Search Users

Returns a personalized list of account suggestions for the given keywords, as Instagram's search box does while typing. These are suggestions selected and ranked for the connected account, rather than complete search results.
      LIMITATIONS: Instagram does not provide a complete, exhaustive search endpoint. Matching accounts may be missing, and suggestions can differ between connected accounts. Results come on a single page, without `next_cursor`.
      

### Example

* Api Key Authentication (apiKey):

```python
import unipile
from unipile.models.people_search_results import PeopleSearchResults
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
    keywords = 'unipile' # str | The keywords used to request account suggestions personalized for the connected account.
    account_id = 'account_id_example' # str | ID of the Account (acc_xxx) to call the method on behalf of.
    limit = 20 # int | The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. (optional) (default to 20)

    try:
        # Search Users
        api_response = api_instance.search_instagram_users(keywords, account_id, limit=limit)
        print("The response of InstagramApi->search_instagram_users:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InstagramApi->search_instagram_users: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keywords** | **str**| The keywords used to request account suggestions personalized for the connected account. | 
 **account_id** | **str**| ID of the Account (acc_xxx) to call the method on behalf of. | 
 **limit** | **int**| The limit of items to be returned. The maximum allowed value depends on the provider. This is a ceiling, not a guarantee: some providers can return fewer items than requested for a given page. | [optional] [default to 20]

### Return type

[**PeopleSearchResults**](PeopleSearchResults.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The people found, as users. |  -  |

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

