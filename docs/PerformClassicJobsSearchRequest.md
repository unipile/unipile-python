# PerformClassicJobsSearchRequest

Structured LinkedIn Jobs filters. Retired filters and values are rejected with HTTP 401; they are never converted to keywords.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **str** | A keyword or group of keywords. | [optional] 
**date_posted** | **str** | The time period when the jobs should have been published.    Native filter : Date posted    | [optional] 
**workplace_type** | **List[str]** | A list of workplace types.    Native filter : Remote    | [optional] 
**seniority** | **List[str]** | A list of experience levels required by the jobs.    Native filter : Experience level    | [optional] 
**employment_status** | **List[str]** | A list of employment statuses.    Native filter : Job type    | [optional] 
**company** | **List[Optional[str]]** | A list of parameter IDs. Use &lt;a href&#x3D;\&quot;https://developer.unipile.com/v2.0/reference/getclassicsearchparameters\&quot;&gt;List Search Parameters&lt;/a&gt; with &#x60;COMPANY&#x60; type to find out the possible values.    Native filter : Company    | [optional] 
**primary_location** | **str** | A parameter ID. Use &lt;a href&#x3D;\&quot;https://developer.unipile.com/v2.0/reference/getclassicsearchparameters\&quot;&gt;List Search Parameters&lt;/a&gt; with &#x60;LOCATION&#x60; type to find out the possible values.    Native filter : Primary location    | [optional] 
**location_radius** | **float** | The distance radius around the location in kilometers.    Native filter : Distance    | [optional] 
**easy_apply** | **bool** | Whether the application can me made directly on LinkedIn.    Native filter : Easy apply    | [optional] 
**has_verifications** | **bool** | Whether the jobs have a verification badge.    Native filter : Has verifications    | [optional] 
**under_10_applicants** | **bool** | Whether the jobs didn&#39;t receive more than 10 applications.    Native filter : Under 10 applicants    | [optional] 
**in_your_network** | **bool** | Whether the jobs have been published by relations of you.    Native filter : In your network    | [optional] 

## Example

```python
from unipile.models.perform_classic_jobs_search_request import PerformClassicJobsSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PerformClassicJobsSearchRequest from a JSON string
perform_classic_jobs_search_request_instance = PerformClassicJobsSearchRequest.from_json(json)
# print the JSON string representation of the object
print(PerformClassicJobsSearchRequest.to_json())

# convert the object into a dict
perform_classic_jobs_search_request_dict = perform_classic_jobs_search_request_instance.to_dict()
# create an instance of PerformClassicJobsSearchRequest from a dict
perform_classic_jobs_search_request_from_dict = PerformClassicJobsSearchRequest.from_dict(perform_classic_jobs_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


