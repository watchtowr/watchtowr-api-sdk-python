# CryptographyPolicyProtocolVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** | Protocol version | 
**today_status** | **str** | Status of the protocol version against the attacks of today | 
**today_basis** | **str** | Basis of the status, with the document that it comes from | 
**known_attacks** | **str** | Named, published attacks on the protocol version, with the document that names each attack. Null when no document names an attack, and when the status is ACCEPTABLE. | [optional] 
**fix** | **str** | What to turn off and what to use in its place. Null when the status is ACCEPTABLE. | [optional] 

## Example

```python
from watchtowr_api_sdk.models.cryptography_policy_protocol_version import CryptographyPolicyProtocolVersion

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyPolicyProtocolVersion from a JSON string
cryptography_policy_protocol_version_instance = CryptographyPolicyProtocolVersion.from_json(json)
# print the JSON string representation of the object
print(CryptographyPolicyProtocolVersion.to_json())

# convert the object into a dict
cryptography_policy_protocol_version_dict = cryptography_policy_protocol_version_instance.to_dict()
# create an instance of CryptographyPolicyProtocolVersion from a dict
cryptography_policy_protocol_version_from_dict = CryptographyPolicyProtocolVersion.from_dict(cryptography_policy_protocol_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


