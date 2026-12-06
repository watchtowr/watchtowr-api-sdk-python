# CryptographyService


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID | 
**port_id** | **int** | Port ID | 
**ip** | **str** | IP Address | [optional] 
**ip_id** | **int** | IP ID | [optional] 
**hostname** | **str** | Hostname | [optional] 
**port** | **int** | Port number | 
**type** | **str** | Protocol | 
**service** | **str** | Service | [optional] 
**last_seen** | **datetime** | Date and time when the service was last seen | 
**business_units** | [**List[ClientBusinessUnit]**](ClientBusinessUnit.md) | Business units of the asset of the service | 
**tls_profile** | [**CryptographyServiceTlsProfile**](CryptographyServiceTlsProfile.md) | Summary of the TLS configuration of the service | [optional] 

## Example

```python
from watchtowr_api_sdk.models.cryptography_service import CryptographyService

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyService from a JSON string
cryptography_service_instance = CryptographyService.from_json(json)
# print the JSON string representation of the object
print(CryptographyService.to_json())

# convert the object into a dict
cryptography_service_dict = cryptography_service_instance.to_dict()
# create an instance of CryptographyService from a dict
cryptography_service_from_dict = CryptographyService.from_dict(cryptography_service_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


