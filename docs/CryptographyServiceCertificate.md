# CryptographyServiceCertificate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the certificate | 
**public_key_info_alg** | **str** | Algorithm of the public key | [optional] 
**public_key_info_size** | **int** | Size of the public key, in bits | [optional] 
**public_key_info_curve** | **str** | Curve of the public key, for an elliptic curve key | [optional] 
**signature_algorithm** | **str** | Signature algorithm | [optional] 
**issuer_organisation** | **str** | Organization of the issuer | [optional] 
**public_key_today_status** | **str** | Status of the public key against the attacks of today. Null when the rule set has no rating for the key. | [optional] 
**signature_algorithm_today_status** | **str** | Status of the signature algorithm against the attacks of today. Null when the rule set has no rating for the algorithm. | [optional] 
**public_key_quantum_verdict** | **str** | Quantum verdict of the public key. Null when the key has no rating. | [optional] 
**signature_algorithm_quantum_verdict** | **str** | Quantum verdict of the signature algorithm. Null when the algorithm has no rating. | [optional] 

## Example

```python
from watchtowr_api_sdk.models.cryptography_service_certificate import CryptographyServiceCertificate

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyServiceCertificate from a JSON string
cryptography_service_certificate_instance = CryptographyServiceCertificate.from_json(json)
# print the JSON string representation of the object
print(CryptographyServiceCertificate.to_json())

# convert the object into a dict
cryptography_service_certificate_dict = cryptography_service_certificate_instance.to_dict()
# create an instance of CryptographyServiceCertificate from a dict
cryptography_service_certificate_from_dict = CryptographyServiceCertificate.from_dict(cryptography_service_certificate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


