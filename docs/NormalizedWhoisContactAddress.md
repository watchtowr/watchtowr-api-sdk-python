# NormalizedWhoisContactAddress


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**street** | **List[str]** | Street lines. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. A withheld street is &#x60;[\&quot;redacted\&quot;]&#x60;. | 
**city** | **str** | City. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**region** | **str** | State or region. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**postal_code** | **str** | Postal code. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**country_code** | **str** | ISO 3166-1 alpha-2 country code, upper case. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_contact_address import NormalizedWhoisContactAddress

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisContactAddress from a JSON string
normalized_whois_contact_address_instance = NormalizedWhoisContactAddress.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisContactAddress.to_json())

# convert the object into a dict
normalized_whois_contact_address_dict = normalized_whois_contact_address_instance.to_dict()
# create an instance of NormalizedWhoisContactAddress from a dict
normalized_whois_contact_address_from_dict = NormalizedWhoisContactAddress.from_dict(normalized_whois_contact_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


