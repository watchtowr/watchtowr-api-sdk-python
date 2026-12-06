# ClientCompromisedEndpointDetailsData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**ClientCompromisedEndpointDetails**](ClientCompromisedEndpointDetails.md) |  | 

## Example

```python
from watchtowr_api_sdk.models.client_compromised_endpoint_details_data import ClientCompromisedEndpointDetailsData

# TODO update the JSON string below
json = "{}"
# create an instance of ClientCompromisedEndpointDetailsData from a JSON string
client_compromised_endpoint_details_data_instance = ClientCompromisedEndpointDetailsData.from_json(json)
# print the JSON string representation of the object
print(ClientCompromisedEndpointDetailsData.to_json())

# convert the object into a dict
client_compromised_endpoint_details_data_dict = client_compromised_endpoint_details_data_instance.to_dict()
# create an instance of ClientCompromisedEndpointDetailsData from a dict
client_compromised_endpoint_details_data_from_dict = ClientCompromisedEndpointDetailsData.from_dict(client_compromised_endpoint_details_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


