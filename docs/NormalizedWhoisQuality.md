# NormalizedWhoisQuality


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | &#x60;complete&#x60;: all key fields were found. &#x60;partial&#x60;: some key fields are missing. &#x60;failed&#x60;: no usable field; use &#x60;raw&#x60;. | 
**redacted** | **List[str]** | JSON paths of the fields that the registry withheld for privacy. | 
**provider_flag** | **str** | Data-quality flag that the provider reported. | 
**warnings** | **List[str]** | Warning codes about the record. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_quality import NormalizedWhoisQuality

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisQuality from a JSON string
normalized_whois_quality_instance = NormalizedWhoisQuality.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisQuality.to_json())

# convert the object into a dict
normalized_whois_quality_dict = normalized_whois_quality_instance.to_dict()
# create an instance of NormalizedWhoisQuality from a dict
normalized_whois_quality_from_dict = NormalizedWhoisQuality.from_dict(normalized_whois_quality_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


