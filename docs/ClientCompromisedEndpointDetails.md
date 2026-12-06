# ClientCompromisedEndpointDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Compromised endpoint ID | 
**hostname** | **str** | Hostname of the compromised endpoint | 
**ip** | **str** | IP address of the compromised endpoint | 
**stealer_id** | **str** | Unique stealer identifier | 
**stealer_family** | **str** | Stealer malware family | 
**status** | **str** | Status of the compromised endpoint | 
**date_compromised** | **str** | Date and time when the endpoint was compromised | 
**operating_system** | **str** | Operating system of the compromised endpoint | 
**malware_path** | **str** | File path where the malware was located | 
**country** | **str** | The ISO 3166-1 alpha-2 code of the country where the compromised endpoint is located, worked out from its IP address. N/A when unknown. | 
**discovery_type** | **str** | The type of the monitored value that matched the compromised endpoint. | 
**discovery_value** | **str** | The monitored email address or URL that matched the compromised endpoint. | 
**discovery_url** | **str** | The URL that the discovered credentials were used on. | 
**discovery_login_username** | **str** | The username that the discovered credentials logged in with. | 
**status_reason** | **str** | The reason given for the current status. | 
**resolved_by** | [**Causer**](Causer.md) | The user who marked the compromised endpoint as resolved. | 
**resolved_at** | **str** | The date and time when the compromised endpoint was marked as resolved. | 
**unrelated_by** | [**Causer**](Causer.md) | The user who marked the compromised endpoint as unrelated to the organization. | 
**unrelated_at** | **str** | The date and time when the compromised endpoint was marked as unrelated to the organization. | 
**harvested_credentials_count** | **int** | The number of credentials harvested from the compromised endpoint. | 
**created_at** | **str** | Date when the endpoint was first discovered | 
**updated_at** | **str** | Date when the endpoint record was last updated | 
**credentials_logs_count** | **int** | The number of credential attempts made with the credentials of the compromised endpoint. Null when the caller cannot view credential attempt logs. | 
**successful_credentials_logs_count** | **int** | The number of successful credential attempts made with the credentials of the compromised endpoint. Null when the caller cannot view credential attempt logs. | 
**appeared_in_stealer_logs_at** | **str** | The date and time of the first credential attempt made with the credentials of the compromised endpoint. Null when there is none, or when the caller cannot view credential attempt logs. | 

## Example

```python
from watchtowr_api_sdk.models.client_compromised_endpoint_details import ClientCompromisedEndpointDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ClientCompromisedEndpointDetails from a JSON string
client_compromised_endpoint_details_instance = ClientCompromisedEndpointDetails.from_json(json)
# print the JSON string representation of the object
print(ClientCompromisedEndpointDetails.to_json())

# convert the object into a dict
client_compromised_endpoint_details_dict = client_compromised_endpoint_details_instance.to_dict()
# create an instance of ClientCompromisedEndpointDetails from a dict
client_compromised_endpoint_details_from_dict = ClientCompromisedEndpointDetails.from_dict(client_compromised_endpoint_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


