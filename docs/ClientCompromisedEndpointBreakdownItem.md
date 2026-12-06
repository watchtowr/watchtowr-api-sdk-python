# ClientCompromisedEndpointBreakdownItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the group. | 
**amount** | **int** | The number of compromised endpoints in the group. | 

## Example

```python
from watchtowr_api_sdk.models.client_compromised_endpoint_breakdown_item import ClientCompromisedEndpointBreakdownItem

# TODO update the JSON string below
json = "{}"
# create an instance of ClientCompromisedEndpointBreakdownItem from a JSON string
client_compromised_endpoint_breakdown_item_instance = ClientCompromisedEndpointBreakdownItem.from_json(json)
# print the JSON string representation of the object
print(ClientCompromisedEndpointBreakdownItem.to_json())

# convert the object into a dict
client_compromised_endpoint_breakdown_item_dict = client_compromised_endpoint_breakdown_item_instance.to_dict()
# create an instance of ClientCompromisedEndpointBreakdownItem from a dict
client_compromised_endpoint_breakdown_item_from_dict = ClientCompromisedEndpointBreakdownItem.from_dict(client_compromised_endpoint_breakdown_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


