# UpdateClientUserBodyDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_type** | **str** | Role type to assign to the user | 
**business_unit_ids** | **List[float]** | Business unit IDs to assign. Required when &#x60;roleType&#x60; is &#x60;BU_USER&#x60; or &#x60;BU_USER_READ_ONLY&#x60;. | 
**locked** | **bool** | Whether the user is locked (prevented from logging in). &#x60;true&#x60; on a user locked by failed logins turns it into an admin lock: their sessions end, and a password reset no longer unlocks them. | 

## Example

```python
from watchtowr_api_sdk.models.update_client_user_body_dto import UpdateClientUserBodyDto

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateClientUserBodyDto from a JSON string
update_client_user_body_dto_instance = UpdateClientUserBodyDto.from_json(json)
# print the JSON string representation of the object
print(UpdateClientUserBodyDto.to_json())

# convert the object into a dict
update_client_user_body_dto_dict = update_client_user_body_dto_instance.to_dict()
# create an instance of UpdateClientUserBodyDto from a dict
update_client_user_body_dto_from_dict = UpdateClientUserBodyDto.from_dict(update_client_user_body_dto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


