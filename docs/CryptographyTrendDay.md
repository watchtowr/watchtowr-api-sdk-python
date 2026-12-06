# CryptographyTrendDay


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** | The UTC day, as YYYY-MM-DD | 
**quantum_ready** | **int** |  | 
**quantum_safe_key_exchange** | **int** |  | 
**post_quantum_not_preferred** | **int** |  | 
**quantum_vulnerable** | **int** |  | 
**no_tls13** | **int** |  | 
**not_assessed** | **int** |  | 

## Example

```python
from watchtowr_api_sdk.models.cryptography_trend_day import CryptographyTrendDay

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyTrendDay from a JSON string
cryptography_trend_day_instance = CryptographyTrendDay.from_json(json)
# print the JSON string representation of the object
print(CryptographyTrendDay.to_json())

# convert the object into a dict
cryptography_trend_day_dict = cryptography_trend_day_instance.to_dict()
# create an instance of CryptographyTrendDay from a dict
cryptography_trend_day_from_dict = CryptographyTrendDay.from_dict(cryptography_trend_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


