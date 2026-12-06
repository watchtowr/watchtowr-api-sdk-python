# PaginatedCryptographyAlgorithms


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[CryptographyAlgorithm]**](CryptographyAlgorithm.md) |  | 
**meta** | [**Meta**](Meta.md) |  | 

## Example

```python
from watchtowr_api_sdk.models.paginated_cryptography_algorithms import PaginatedCryptographyAlgorithms

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedCryptographyAlgorithms from a JSON string
paginated_cryptography_algorithms_instance = PaginatedCryptographyAlgorithms.from_json(json)
# print the JSON string representation of the object
print(PaginatedCryptographyAlgorithms.to_json())

# convert the object into a dict
paginated_cryptography_algorithms_dict = paginated_cryptography_algorithms_instance.to_dict()
# create an instance of PaginatedCryptographyAlgorithms from a dict
paginated_cryptography_algorithms_from_dict = PaginatedCryptographyAlgorithms.from_dict(paginated_cryptography_algorithms_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


