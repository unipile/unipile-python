# PeopleSearchResults1DataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**object** | **str** |  | 
**id** | **str** | The ID of the user. | 
**member_id** | **str** | The LinkedIn internal member ID of the user. | [optional] 
**display_name** | **str** | The display name of the User. | 
**public_identifier** | **str** | The public identifier of the User. | [optional] 
**profile_url** | **str** | The profile URL of the User. | [optional] 
**public_picture_url** | **str** | The public picture URL of the User. | [optional] 
**public_picture_url_large** | **str** | The public picture URL of the User in large size. | [optional] 
**relations_count** | **float** | The number of relations of the User. | [optional] 
**location** | **str** | The location of the User. | [optional] 
**headline** | **str** | The headline of the User. | [optional] 
**network_distance** | **str** | Network distance to a User.       &#x60;SELF&#x60;: Yourself.       &#x60;FIRST_DEGREE&#x60;: 1st degree connection.       &#x60;SECOND_DEGREE&#x60;: 2nd degree connection (connection of a 1st degree).       &#x60;THIRD_DEGREE&#x60;: 3rd degree connection (connection of a 2nd degree).       &#x60;OUT_OF_NETWORK&#x60;: Unreachable user.&#39; | 
**can_send_inmail** | **bool** | Whether it is possible to send an inMail to this User. | [optional] 
**product** | **str** |  | 
**ai_summary** | **str** | An AI-generated summary of how this person matches the search, when available. | [optional] 
**followers_count** | **float** | The number of the followers of the User. | [optional] 
**industry** | **str** | The industry to which the User belongs. | [optional] 
**is_verified** | **bool** | Whether the User has a verified account. | [optional] 
**keywords_match** | **str** | The search terms that produced this result. | [optional] 
**is_premium** | **bool** | Whether the User has a premium account. | [optional] 
**is_open_profile** | **bool** | Whether the User has an Open Profile. The Open Profile feature allows anyone on LinkedIn to contact a Premium member for free. | [optional] 
**shared_relations_count** | **float** | The number of relations that you share with the User. | [optional] 
**website_url** | **str** | The URL of the website provided by the User. | [optional] 
**portfolio_url** | **str** | The URL of the portfolio provided by the User. | [optional] 
**services_page_url** | **str** | The LinkedIn internal URL of the User&#39;s services page. | [optional] 

## Example

```python
from unipile.models.people_search_results1_data_inner import PeopleSearchResults1DataInner

# TODO update the JSON string below
json = "{}"
# create an instance of PeopleSearchResults1DataInner from a JSON string
people_search_results1_data_inner_instance = PeopleSearchResults1DataInner.from_json(json)
# print the JSON string representation of the object
print(PeopleSearchResults1DataInner.to_json())

# convert the object into a dict
people_search_results1_data_inner_dict = people_search_results1_data_inner_instance.to_dict()
# create an instance of PeopleSearchResults1DataInner from a dict
people_search_results1_data_inner_from_dict = PeopleSearchResults1DataInner.from_dict(people_search_results1_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


