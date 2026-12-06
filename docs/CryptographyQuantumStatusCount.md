# CryptographyQuantumStatusCount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quantum_status** | **str** | Quantum status | 
**count** | **int** | Number of TLS services with the quantum status | 

## Example

```python
from watchtowr_api_sdk.models.cryptography_quantum_status_count import CryptographyQuantumStatusCount

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyQuantumStatusCount from a JSON string
cryptography_quantum_status_count_instance = CryptographyQuantumStatusCount.from_json(json)
# print the JSON string representation of the object
print(CryptographyQuantumStatusCount.to_json())

# convert the object into a dict
cryptography_quantum_status_count_dict = cryptography_quantum_status_count_instance.to_dict()
# create an instance of CryptographyQuantumStatusCount from a dict
cryptography_quantum_status_count_from_dict = CryptographyQuantumStatusCount.from_dict(cryptography_quantum_status_count_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


