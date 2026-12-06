# CryptographyTodayStatusCount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**today_status** | **str** | Status against the attacks of today | 
**count** | **int** | Number of TLS services with the status | 

## Example

```python
from watchtowr_api_sdk.models.cryptography_today_status_count import CryptographyTodayStatusCount

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographyTodayStatusCount from a JSON string
cryptography_today_status_count_instance = CryptographyTodayStatusCount.from_json(json)
# print the JSON string representation of the object
print(CryptographyTodayStatusCount.to_json())

# convert the object into a dict
cryptography_today_status_count_dict = cryptography_today_status_count_instance.to_dict()
# create an instance of CryptographyTodayStatusCount from a dict
cryptography_today_status_count_from_dict = CryptographyTodayStatusCount.from_dict(cryptography_today_status_count_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


