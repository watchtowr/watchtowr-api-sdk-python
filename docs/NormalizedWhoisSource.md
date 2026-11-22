# NormalizedWhoisSource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** | WHOIS provider that the record came from. Null when it was built from stored data or by the platform. | 
**format** | **str** | Form of the source data. &#x60;none&#x60;: not parsed from a source (a private IP address, or a total failure). | 
**server** | **str** | WHOIS or RDAP server that answered. | 
**fetched_at** | **datetime** | When the source data was fetched. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 
**includes_referral** | **bool** | Whether the record includes data from a referral WHOIS server. | 
**normalizer_version** | **str** | Semantic version of the normalizer that built the record. | 
**parser** | **str** | Parser and its version, for text records. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_source import NormalizedWhoisSource

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisSource from a JSON string
normalized_whois_source_instance = NormalizedWhoisSource.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisSource.to_json())

# convert the object into a dict
normalized_whois_source_dict = normalized_whois_source_instance.to_dict()
# create an instance of NormalizedWhoisSource from a dict
normalized_whois_source_from_dict = NormalizedWhoisSource.from_dict(normalized_whois_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


