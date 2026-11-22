# NormalizedWhoisDates


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_at** | **datetime** | Registration date. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 
**updated_at** | **datetime** | Last update date. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 
**expires_at** | **datetime** | Expiration date at the registry. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 
**registrar_expires_at** | **datetime** | Expiration date at the registrar. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 
**registry_updated_at** | **datetime** | Last update of the registry database. ISO 8601 UTC with a &#x60;Z&#x60; suffix. | 

## Example

```python
from watchtowr_api_sdk.models.normalized_whois_dates import NormalizedWhoisDates

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedWhoisDates from a JSON string
normalized_whois_dates_instance = NormalizedWhoisDates.from_json(json)
# print the JSON string representation of the object
print(NormalizedWhoisDates.to_json())

# convert the object into a dict
normalized_whois_dates_dict = normalized_whois_dates_instance.to_dict()
# create an instance of NormalizedWhoisDates from a dict
normalized_whois_dates_from_dict = NormalizedWhoisDates.from_dict(normalized_whois_dates_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


