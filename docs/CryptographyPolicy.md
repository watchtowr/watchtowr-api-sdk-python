# CryptographyPolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**profile_id** | **str** | ID of the rule set that gives the ratings | 
**profile_name** | **str** | Name of the standard | 
**description** | **str** | Documents that the rule set follows, and where the rating follows the IETF | 
**catalog_version** | **int** | Version of the rule set. It increases when a change changes a status or a verdict. | 
**protocol_versions** | [**List[CryptographyPolicyProtocolVersion]**](CryptographyPolicyProtocolVersion.md) | Status of each protocol version against the attacks of today, from the newest version to the oldest | 
**quantum_vulnerable_deprecated_after** | **int** | Last year in which a quantum-vulnerable public-key algorithm is not deprecated | 
**quantum_vulnerable_disallowed_after** | **int** | Last year in which a quantum-vulnerable public-key algorithm is allowed | 
**quantum_migration_basis** | **str** | Basis of the two years, with the document that it comes from | 

## Example

```python
from watchtowr_api_sdk.models.cryptography_policy import CryptographyPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyPolicy from a JSON string
cryptography_policy_instance = CryptographyPolicy.from_json(json)
# print the JSON string representation of the object
print(CryptographyPolicy.to_json())

# convert the object into a dict
cryptography_policy_dict = cryptography_policy_instance.to_dict()
# create an instance of CryptographyPolicy from a dict
cryptography_policy_from_dict = CryptographyPolicy.from_dict(cryptography_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


