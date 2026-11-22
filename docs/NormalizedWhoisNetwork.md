# NormalizedWhoisNetwork


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cidr** | **List[str]** | CIDRs of the block. | 
**start_address** | **str** | First address of the block. | 
**end_address** | **str** | Last address of the block. | 
**name** | **str** | Network name. | 
**handle** | **str** | Registry handle. | 
**organization** | **str** | Organization that holds the block. | 
**description** | **str** | Description lines, joined with newlines. | 
**country_code** | **str** | Country code. | 
**region** | **str** | State or region. | 
**city** | **str** | City. | 
**address** | **str** | Street address. | 
**postal_code** | **str** | Postal code. | 
**emails** | **List[str]** | Contact emails of the block. | 
**abuse_email** | **str** | Abuse contact email. | 
**created_at** | **datetime** | Registration date. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 
**updated_at** | **datetime** | Last update date. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 
**from_referral** | **bool** | Whether the block came from a referral WHOIS server. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_network import NormalizedWhoisNetwork

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisNetwork from a JSON string
normalized_whois_network_instance = NormalizedWhoisNetwork.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisNetwork.to_json())

# convert the object into a dict
normalized_whois_network_dict = normalized_whois_network_instance.to_dict()
# create an instance of NormalizedWhoisNetwork from a dict
normalized_whois_network_from_dict = NormalizedWhoisNetwork.from_dict(normalized_whois_network_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


