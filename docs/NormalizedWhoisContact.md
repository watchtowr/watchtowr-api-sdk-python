# NormalizedWhoisContact


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role** | **str** | Role of the contact. | 
**name** | **str** | Name. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**organization** | **str** | Organization. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**email** | **str** | Email. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**phone** | **str** | Phone. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**fax** | **str** | Fax. The literal string &#x60;redacted&#x60; means that the registry withheld the value for privacy. | 
**contact_uri** | **str** | Web form or URI to contact the holder (http or https only). | 
**address** | [**NormalizedWhoisContactAddress**](NormalizedWhoisContactAddress.md) |  | 
**privacy_service** | **bool** | Whether the contact is a privacy or proxy service instead of the real holder. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_contact import NormalizedWhoisContact

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisContact from a JSON string
normalized_whois_contact_instance = NormalizedWhoisContact.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisContact.to_json())

# convert the object into a dict
normalized_whois_contact_dict = normalized_whois_contact_instance.to_dict()
# create an instance of NormalizedWhoisContact from a dict
normalized_whois_contact_from_dict = NormalizedWhoisContact.from_dict(normalized_whois_contact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


