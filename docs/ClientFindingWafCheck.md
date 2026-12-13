# ClientFindingWafCheck


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**finding_id** | **int** |  | 
**waf_check_status** | **str** |  | 
**status_occurred_at** | **datetime** |  | 

## Example

```python
from watchtowr_api_sdk.models.client_finding_waf_check import ClientFindingWafCheck

# TODO update the JSON string below
json = "{}"
# create an instance of ClientFindingWafCheck from a JSON string
client_finding_waf_check_instance = ClientFindingWafCheck.from_json(json)
# print the JSON string representation of the object
print(ClientFindingWafCheck.to_json())

# convert the object into a dict
client_finding_waf_check_dict = client_finding_waf_check_instance.to_dict()
# create an instance of ClientFindingWafCheck from a dict
client_finding_waf_check_from_dict = ClientFindingWafCheck.from_dict(client_finding_waf_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


