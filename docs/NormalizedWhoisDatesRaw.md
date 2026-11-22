# NormalizedWhoisDatesRaw


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_at** | **str** | Registration date as the source wrote it. | 
**updated_at** | **str** | Last update date as the source wrote it. | 
**expires_at** | **str** | Expiration date as the source wrote it. | 
**registrar_expires_at** | **str** | Registrar expiration date as the source wrote it. | 
**registry_updated_at** | **str** | Registry database update as the source wrote it. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_dates_raw import NormalizedWhoisDatesRaw

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisDatesRaw from a JSON string
normalized_whois_dates_raw_instance = NormalizedWhoisDatesRaw.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisDatesRaw.to_json())

# convert the object into a dict
normalized_whois_dates_raw_dict = normalized_whois_dates_raw_instance.to_dict()
# create an instance of NormalizedWhoisDatesRaw from a dict
normalized_whois_dates_raw_from_dict = NormalizedWhoisDatesRaw.from_dict(normalized_whois_dates_raw_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


