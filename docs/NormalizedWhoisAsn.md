# NormalizedWhoisAsn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **int** | AS number. | 
**cidr** | **str** | Network block (CIDR) that the ASN lookup matched. | 
**country_code** | **str** | Country code from the ASN lookup. | 
**registry** | **str** | Regional internet registry. | 
**description** | **str** | Name of the autonomous system. | 
**allocated_at** | **date** | Allocation date (YYYY-MM-DD). | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_asn import NormalizedWhoisAsn

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisAsn from a JSON string
normalized_whois_asn_instance = NormalizedWhoisAsn.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisAsn.to_json())

# convert the object into a dict
normalized_whois_asn_dict = normalized_whois_asn_instance.to_dict()
# create an instance of NormalizedWhoisAsn from a dict
normalized_whois_asn_from_dict = NormalizedWhoisAsn.from_dict(normalized_whois_asn_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


