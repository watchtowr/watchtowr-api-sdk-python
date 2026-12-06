# CryptographySummaryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**CryptographySummary**](CryptographySummary.md) |  | 

## Example

```python
from watchtowr_api_sdk.models.cryptography_summary_response import CryptographySummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographySummaryResponse from a JSON string
cryptography_summary_response_instance = CryptographySummaryResponse.from_json(json)
# print the JSON string representation of the object
print(CryptographySummaryResponse.to_json())

# convert the object into a dict
cryptography_summary_response_dict = cryptography_summary_response_instance.to_dict()
# create an instance of CryptographySummaryResponse from a dict
cryptography_summary_response_from_dict = CryptographySummaryResponse.from_dict(cryptography_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


