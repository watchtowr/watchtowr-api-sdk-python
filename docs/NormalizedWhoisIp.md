# NormalizedWhoisIp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **float** | Schema version of the record. | 
**kind** | **str** | Kind of the record. | 
**source** | [**NormalizedWhoisSource**](NormalizedWhoisSource.md) |  | 
**quality** | [**NormalizedWhoisQuality**](NormalizedWhoisQuality.md) |  | 
**ip** | **str** | IP address that was looked up. | 
**asn** | [**NormalizedWhoisAsn**](NormalizedWhoisAsn.md) |  | 
**networks** | [**List[NormalizedWhoisNetwork]**](NormalizedWhoisNetwork.md) | Network blocks, most specific first. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_ip import NormalizedWhoisIp

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisIp from a JSON string
normalized_whois_ip_instance = NormalizedWhoisIp.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisIp.to_json())

# convert the object into a dict
normalized_whois_ip_dict = normalized_whois_ip_instance.to_dict()
# create an instance of NormalizedWhoisIp from a dict
normalized_whois_ip_from_dict = NormalizedWhoisIp.from_dict(normalized_whois_ip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


