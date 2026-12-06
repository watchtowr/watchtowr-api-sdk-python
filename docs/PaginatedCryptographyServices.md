# PaginatedCryptographyServices


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[CryptographyService]**](CryptographyService.md) |  | 
**meta** | [**Meta**](Meta.md) |  | 

## Example

```python
from watchtowr_api_sdk.models.paginated_cryptography_services import PaginatedCryptographyServices

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedCryptographyServices from a JSON string
paginated_cryptography_services_instance = PaginatedCryptographyServices.from_json(json)
# print the JSON string representation of the object
print(PaginatedCryptographyServices.to_json())

# convert the object into a dict
paginated_cryptography_services_dict = paginated_cryptography_services_instance.to_dict()
# create an instance of PaginatedCryptographyServices from a dict
paginated_cryptography_services_from_dict = PaginatedCryptographyServices.from_dict(paginated_cryptography_services_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


