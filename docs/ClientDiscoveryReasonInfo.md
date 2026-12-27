# ClientDiscoveryReasonInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**technique** | **str** | The discovery technique code. The value &#x60;unknown&#x60; means the technique could not be determined. New codes can be added. | 
**sub_technique** | **str** | The sub-technique code, when the technique has one. | 
**value** | **str** | The value that led to the asset (for example the host it resolved from). | 
**technique_label** | **str** | The display label of the technique. | 
**sub_technique_label** | **str** | The display label of the sub-technique. | 
**icon_key** | **str** | The icon of the technique. Known values: &#x60;whois&#x60;, &#x60;certificate&#x60;, &#x60;dns&#x60;, &#x60;web&#x60;, &#x60;search&#x60;, &#x60;code&#x60;, &#x60;cloud&#x60;, &#x60;saas&#x60;, &#x60;package&#x60;, &#x60;container&#x60;, &#x60;mobile&#x60;, &#x60;credential&#x60;, &#x60;seed&#x60;, &#x60;network&#x60;, &#x60;generic&#x60;. | 
**group** | **str** | The group of the technique. | 
**value_kind** | **str** | The kind of the value. Known values: &#x60;domain&#x60;, &#x60;host&#x60;, &#x60;email&#x60;, &#x60;ip&#x60;, &#x60;cidr&#x60;, &#x60;url&#x60;, &#x60;text&#x60;. | 
**platform** | **str** | The platform code where the technique found the asset (for example a container registry), or null. | 
**platform_label** | **str** | The display label of the platform, or null. | 
**module** | **str** | The source module of the asset at the time the reason was recorded. | 
**observed_at** | **datetime** | The time the reason was last recorded. | 
**evidence** | [**ClientDiscoveryReasonEvidence**](ClientDiscoveryReasonEvidence.md) | The supporting record of the reason, or null. | 
**origin** | **str** | How the reason was recorded. Known values: &#x60;emitted&#x60;, &#x60;backfilled&#x60;, &#x60;derived&#x60;. | 

## Example

```python
from watchtowr_api_sdk.models.client_discovery_reason_info import ClientDiscoveryReasonInfo

# TODO update the JSON string below
json = "{}"
# create an instance of ClientDiscoveryReasonInfo from a JSON string
client_discovery_reason_info_instance = ClientDiscoveryReasonInfo.from_json(json)
# print the JSON string representation of the object
print(ClientDiscoveryReasonInfo.to_json())

# convert the object into a dict
client_discovery_reason_info_dict = client_discovery_reason_info_instance.to_dict()
# create an instance of ClientDiscoveryReasonInfo from a dict
client_discovery_reason_info_from_dict = ClientDiscoveryReasonInfo.from_dict(client_discovery_reason_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


