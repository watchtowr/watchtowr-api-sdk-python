# UpdateClientCompromisedEndpointStatusDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | The new status of the compromised endpoint. | 
**status_reason** | **str** | The reason for the new status. | [optional] 

## Example

```python
from watchtowr_api_sdk.models.update_client_compromised_endpoint_status_dto import UpdateClientCompromisedEndpointStatusDto

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateClientCompromisedEndpointStatusDto from a JSON string
update_client_compromised_endpoint_status_dto_instance = UpdateClientCompromisedEndpointStatusDto.from_json(json)
# print the JSON string representation of the object
print(UpdateClientCompromisedEndpointStatusDto.to_json())

# convert the object into a dict
update_client_compromised_endpoint_status_dto_dict = update_client_compromised_endpoint_status_dto_instance.to_dict()
# create an instance of UpdateClientCompromisedEndpointStatusDto from a dict
update_client_compromised_endpoint_status_dto_from_dict = UpdateClientCompromisedEndpointStatusDto.from_dict(update_client_compromised_endpoint_status_dto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


