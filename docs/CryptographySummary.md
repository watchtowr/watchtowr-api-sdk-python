# CryptographySummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quantum_status_counts** | [**List[CryptographyQuantumStatusCount]**](CryptographyQuantumStatusCount.md) | Number of TLS services for each quantum status | 
**today_status_counts** | [**List[CryptographyTodayStatusCount]**](CryptographyTodayStatusCount.md) | Number of TLS services for each status against the attacks of today | 
**trend** | [**List[CryptographyTrendDay]**](CryptographyTrendDay.md) | Number of TLS services of the full organization for each quantum status, for each day, from the oldest day to the newest. A day with no record is not in the list. Null when the request has a business unit filter, and for a user that is limited to business units. | [optional] 
**policy** | [**CryptographyPolicy**](CryptographyPolicy.md) | Rule set that gives the ratings of the algorithms and of the services | 

## Example

```python
from watchtowr_api_sdk.models.cryptography_summary import CryptographySummary

# TODO update the JSON string below
json = "{}"
# create an instance of CryptographySummary from a JSON string
cryptography_summary_instance = CryptographySummary.from_json(json)
# print the JSON string representation of the object
print(CryptographySummary.to_json())

# convert the object into a dict
cryptography_summary_dict = cryptography_summary_instance.to_dict()
# create an instance of CryptographySummary from a dict
cryptography_summary_from_dict = CryptographySummary.from_dict(cryptography_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


