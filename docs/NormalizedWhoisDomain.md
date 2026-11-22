# NormalizedWhoisDomain


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **float** | Schema version of the record. | 
**kind** | **str** | Kind of the record. | 
**source** | [**NormalizedWhoisSource**](NormalizedWhoisSource.md) |  | 
**quality** | [**NormalizedWhoisQuality**](NormalizedWhoisQuality.md) |  | 
**domain** | [**NormalizedWhoisDomainName**](NormalizedWhoisDomainName.md) |  | 
**dates** | [**NormalizedWhoisDates**](NormalizedWhoisDates.md) |  | 
**dates_raw** | [**NormalizedWhoisDatesRaw**](NormalizedWhoisDatesRaw.md) |  | 
**registrar** | [**NormalizedWhoisRegistrar**](NormalizedWhoisRegistrar.md) |  | 
**reseller** | **str** | Reseller of the domain. | 
**contacts** | [**List[NormalizedWhoisContact]**](NormalizedWhoisContact.md) | Contacts in the order registrant, administrative, technical, billing. Only the roles that the record has. | 
**name_servers** | **List[str]** | Name servers: lower case, unique, sorted. | 
**status** | **List[str]** | RDAP status values (the IANA RDAP JSON Values registry): unique, sorted. | 
**status_raw** | **List[str]** | Status values as the source wrote them, without ICANN URLs. | 
**dnssec** | **bool** | Whether the domain is signed with DNSSEC. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_domain import NormalizedWhoisDomain

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisDomain from a JSON string
normalized_whois_domain_instance = NormalizedWhoisDomain.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisDomain.to_json())

# convert the object into a dict
normalized_whois_domain_dict = normalized_whois_domain_instance.to_dict()
# create an instance of NormalizedWhoisDomain from a dict
normalized_whois_domain_from_dict = NormalizedWhoisDomain.from_dict(normalized_whois_domain_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


