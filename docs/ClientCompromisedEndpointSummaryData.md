# ClientCompromisedEndpointSummaryData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**ClientCompromisedEndpointSummary**](ClientCompromisedEndpointSummary.md) |  | 

## Example

```python
from watchtowr_api_sdk.models.client_compromised_endpoint_summary_data import ClientCompromisedEndpointSummaryData

# TODO update the JSON string below
json = "{}"
# create an instance of ClientCompromisedEndpointSummaryData from a JSON string
client_compromised_endpoint_summary_data_instance = ClientCompromisedEndpointSummaryData.from_json(json)
# print the JSON string representation of the object
print(ClientCompromisedEndpointSummaryData.to_json())

# convert the object into a dict
client_compromised_endpoint_summary_data_dict = client_compromised_endpoint_summary_data_instance.to_dict()
# create an instance of ClientCompromisedEndpointSummaryData from a dict
client_compromised_endpoint_summary_data_from_dict = ClientCompromisedEndpointSummaryData.from_dict(client_compromised_endpoint_summary_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


