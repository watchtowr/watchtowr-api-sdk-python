# Hunt


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID | 
**type** | **str** | Type | 
**created_at** | **datetime** | Created at | 
**updated_at** | **datetime** | Updated at | 
**total_findings** | **int** | Total findings related to this hunt | 
**total_assets** | **int** | Total assets related to this hunt | 
**hunt_request_type** | **str** | Hunt request type | 
**rapid_exposure_mechanism** | **str** | Rapid exposure mechanism | [optional] 
**confidence** | **str** | How sure watchTowr is of the hunt result. watchTowr sets it from the rapid exposure mechanism of the hunt. Null when the hunt has no confidence, when the hunt is not covered, or when hunt confidence is not enabled for your organization. | 
**tlp** | **str** | The Traffic Light Protocol (TLP) marking of the hunt. | 
**title** | **str** | Title | 
**status** | **str** | Status | 
**cves** | **List[str]** | CVE identifiers linked to this hunt. Empty when no CVEs are linked. | 

## Example

```python
from watchtowr_api_sdk.models.hunt import Hunt

# TODO update the JSON string below
json = "{}"
# create an instance of Hunt from a JSON string
hunt_instance = Hunt.from_json(json)
# print the JSON string representation of the object
print(Hunt.to_json())

# convert the object into a dict
hunt_dict = hunt_instance.to_dict()
# create an instance of Hunt from a dict
hunt_from_dict = Hunt.from_dict(hunt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


