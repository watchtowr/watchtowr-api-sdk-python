# CryptographyAlgorithm


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | Kind of the algorithm | 
**name** | **str** | Name of the algorithm: a protocol version, a cipher suite, a key exchange group, a signature algorithm or a key type | 
**quantum_verdict** | **str** | Quantum verdict of the algorithm. Null when the algorithm has no rating. | [optional] 
**quantum_basis** | **str** | Basis of the quantum verdict, with the document that it comes from. Null when the algorithm is not known. | [optional] 
**today_status** | **str** | Status of the algorithm against the attacks of today. Null when the rule set has no rating for the algorithm. | [optional] 
**today_basis** | **str** | Basis of the status against the attacks of today, with the document that it comes from. Null when the status is null. | [optional] 
**known_attacks** | **str** | Named, published attacks on the algorithm, with the document that names each attack. Null when no document names an attack, and when the status of today is ACCEPTABLE or null. The example is that of a cipher suite with RC4. | [optional] 
**fix** | **str** | What to turn off and what to use in its place. Null when the status of today is ACCEPTABLE or null. The example is that of a cipher suite with RC4. | [optional] 
**amount** | **int** | Number of TLS services that use a protocol version, a cipher suite or a key exchange group. Number of certificates that use a signature algorithm or a key type. | 

## Example

```python
from watchtowr_api_sdk.models.cryptography_algorithm import CryptographyAlgorithm

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyAlgorithm from a JSON string
cryptography_algorithm_instance = CryptographyAlgorithm.from_json(json)
# print the JSON string representation of the object
print(CryptographyAlgorithm.to_json())

# convert the object into a dict
cryptography_algorithm_dict = cryptography_algorithm_instance.to_dict()
# create an instance of CryptographyAlgorithm from a dict
cryptography_algorithm_from_dict = CryptographyAlgorithm.from_dict(cryptography_algorithm_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


