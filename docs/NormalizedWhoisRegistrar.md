# NormalizedWhoisRegistrar


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Registrar name. | 
**iana_id** | **int** | IANA ID of the registrar. | 
**url** | **str** | Registrar website (http or https only). | 
**whois_server** | **str** | WHOIS server of the registrar. | 
**abuse** | [**NormalizedWhoisRegistrarAbuse**](NormalizedWhoisRegistrarAbuse.md) |  | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_registrar import NormalizedWhoisRegistrar

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisRegistrar from a JSON string
normalized_whois_registrar_instance = NormalizedWhoisRegistrar.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisRegistrar.to_json())

# convert the object into a dict
normalized_whois_registrar_dict = normalized_whois_registrar_instance.to_dict()
# create an instance of NormalizedWhoisRegistrar from a dict
normalized_whois_registrar_from_dict = NormalizedWhoisRegistrar.from_dict(normalized_whois_registrar_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


