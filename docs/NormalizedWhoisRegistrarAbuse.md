# NormalizedWhoisRegistrarAbuse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** | Abuse contact email of the registrar. | 
**phone** | **str** | Abuse contact phone of the registrar. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_registrar_abuse import NormalizedWhoisRegistrarAbuse

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisRegistrarAbuse from a JSON string
normalized_whois_registrar_abuse_instance = NormalizedWhoisRegistrarAbuse.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisRegistrarAbuse.to_json())

# convert the object into a dict
normalized_whois_registrar_abuse_dict = normalized_whois_registrar_abuse_instance.to_dict()
# create an instance of NormalizedWhoisRegistrarAbuse from a dict
normalized_whois_registrar_abuse_from_dict = NormalizedWhoisRegistrarAbuse.from_dict(normalized_whois_registrar_abuse_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


