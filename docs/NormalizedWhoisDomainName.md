# NormalizedWhoisDomainName


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Domain name: lower-case ASCII (punycode), no trailing dot. | 
**unicode_name** | **str** | Unicode form of an internationalized domain name. | 
**registry_id** | **str** | Registry object ID of the domain. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_domain_name import NormalizedWhoisDomainName

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisDomainName from a JSON string
normalized_whois_domain_name_instance = NormalizedWhoisDomainName.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisDomainName.to_json())

# convert the object into a dict
normalized_whois_domain_name_dict = normalized_whois_domain_name_instance.to_dict()
# create an instance of NormalizedWhoisDomainName from a dict
normalized_whois_domain_name_from_dict = NormalizedWhoisDomainName.from_dict(normalized_whois_domain_name_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


