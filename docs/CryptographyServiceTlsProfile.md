# CryptographyServiceTlsProfile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quantum_status** | **str** | Quantum status of the service | 
**today_status** | **str** | Status of the service against the attacks of today: the worst status of its protocol versions, cipher suites, key exchange groups and certificate. NOT_ASSESSED when no algorithm of the service is DISALLOWED or DEPRECATED, and the protocol versions are not assessed or the scan did not report the service as a TLS service. | 
**not_assessed_reason** | **str** | Why the quantum status is NOT_ASSESSED. Null for the other statuses. | [optional] 
**supported_protocol_versions** | **List[str]** | Protocol versions that the service accepts, from the newest to the oldest | 
**unsupported_protocol_versions** | **List[str]** | Protocol versions that the service refuses, from the newest to the oldest | 
**chosen_group** | **str** | Key exchange group that the service chooses | [optional] 
**is_chosen_group_post_quantum** | **bool** | True when the chosen key exchange group is a post-quantum group | 
**accepts_post_quantum_group** | **bool** | True when the service accepts one or more post-quantum key exchange groups | 
**accepted_group_count** | **int** | Number of key exchange groups that the service accepts. Null when the key exchange is not assessed. | [optional] 
**cipher_suite_count** | **int** | Number of cipher suites that the service accepts. Null when the cipher suites are not assessed. | [optional] 
**weak_cipher_suite_count** | **int** | Number of weak cipher suites that the service accepts. Null when the cipher suites are not assessed. | [optional] 
**assessed_at** | **datetime** | Date and time of the newest assessment | [optional] 
**certificate** | [**CryptographyServiceCertificate**](CryptographyServiceCertificate.md) | Certificate of the service | [optional] 

## Example

```python
from watchtowr_api_sdk.models.cryptography_service_tls_profile import CryptographyServiceTlsProfile

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyServiceTlsProfile from a JSON string
cryptography_service_tls_profile_instance = CryptographyServiceTlsProfile.from_json(json)
# print the JSON string representation of the object
print(CryptographyServiceTlsProfile.to_json())

# convert the object into a dict
cryptography_service_tls_profile_dict = cryptography_service_tls_profile_instance.to_dict()
# create an instance of CryptographyServiceTlsProfile from a dict
cryptography_service_tls_profile_from_dict = CryptographyServiceTlsProfile.from_dict(cryptography_service_tls_profile_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


