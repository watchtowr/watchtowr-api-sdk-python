# ClientFindingWafCheckResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**ClientFindingWafCheck**](ClientFindingWafCheck.md) |  | 

## Example

```python
from watchtowr_api_sdk.models.client_finding_waf_check_response import ClientFindingWafCheckResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ClientFindingWafCheckResponse from a JSON string
client_finding_waf_check_response_instance = ClientFindingWafCheckResponse.from_json(json)
# print the JSON string representation of the object
print(ClientFindingWafCheckResponse.to_json())

# convert the object into a dict
client_finding_waf_check_response_dict = client_finding_waf_check_response_instance.to_dict()
# create an instance of ClientFindingWafCheckResponse from a dict
client_finding_waf_check_response_from_dict = ClientFindingWafCheckResponse.from_dict(client_finding_waf_check_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


