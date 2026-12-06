# ClientCompromisedEndpointSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_compromised_endpoints** | **int** | The number of compromised endpoints. | 
**total_harvested_credentials** | **int** | The number of credentials harvested from all compromised endpoints. | 
**total_pending_compromised_endpoints** | **int** | The number of compromised endpoints with the pending status. | 
**total_stealer_families** | **int** | The number of distinct stealer families. | 
**unique_countries** | **List[str]** | The ISO 3166-1 alpha-2 codes of the countries with compromised endpoints. | 
**top_countries_breakdown** | [**List[ClientCompromisedEndpointBreakdownItem]**](ClientCompromisedEndpointBreakdownItem.md) | The three countries with the most compromised endpoints. | 
**stealer_family_breakdown** | [**List[ClientCompromisedEndpointBreakdownItem]**](ClientCompromisedEndpointBreakdownItem.md) | The compromised endpoints by stealer family, most common first (top 20). | 
**operating_system_breakdown** | [**List[ClientCompromisedEndpointBreakdownItem]**](ClientCompromisedEndpointBreakdownItem.md) | The compromised endpoints by operating system family. | 
**status_breakdown** | [**List[ClientCompromisedEndpointBreakdownItem]**](ClientCompromisedEndpointBreakdownItem.md) | The compromised endpoints by status. | 

## Example

```python
from watchtowr_api_sdk.models.client_compromised_endpoint_summary import ClientCompromisedEndpointSummary

# TODO update the JSON string below
json = "{}"
# create an instance of ClientCompromisedEndpointSummary from a JSON string
client_compromised_endpoint_summary_instance = ClientCompromisedEndpointSummary.from_json(json)
# print the JSON string representation of the object
print(ClientCompromisedEndpointSummary.to_json())

# convert the object into a dict
client_compromised_endpoint_summary_dict = client_compromised_endpoint_summary_instance.to_dict()
# create an instance of ClientCompromisedEndpointSummary from a dict
client_compromised_endpoint_summary_from_dict = ClientCompromisedEndpointSummary.from_dict(client_compromised_endpoint_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


