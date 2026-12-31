# GetClassicCompanyProfile200ResponseInsightsHeadcountGrowthInner

An employee headcount measurement at a specific date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** | The date of the marker. Uses ISO 8601 en_US datetime (MM/DD/YYYY). | 
**headcount** | **float** | The number of employees at the specified date. | 

## Example

```python
from unipile.models.get_classic_company_profile200_response_insights_headcount_growth_inner import GetClassicCompanyProfile200ResponseInsightsHeadcountGrowthInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetClassicCompanyProfile200ResponseInsightsHeadcountGrowthInner from a JSON string
get_classic_company_profile200_response_insights_headcount_growth_inner_instance = GetClassicCompanyProfile200ResponseInsightsHeadcountGrowthInner.from_json(json)
# print the JSON string representation of the object
print(GetClassicCompanyProfile200ResponseInsightsHeadcountGrowthInner.to_json())

# convert the object into a dict
get_classic_company_profile200_response_insights_headcount_growth_inner_dict = get_classic_company_profile200_response_insights_headcount_growth_inner_instance.to_dict()
# create an instance of GetClassicCompanyProfile200ResponseInsightsHeadcountGrowthInner from a dict
get_classic_company_profile200_response_insights_headcount_growth_inner_from_dict = GetClassicCompanyProfile200ResponseInsightsHeadcountGrowthInner.from_dict(get_classic_company_profile200_response_insights_headcount_growth_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


