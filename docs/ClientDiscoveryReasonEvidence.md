# ClientDiscoveryReasonEvidence


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The kind of record that supports the reason. Known values: &#x60;dns_record&#x60;, &#x60;seed&#x60;, &#x60;integration&#x60;, &#x60;whois&#x60;, &#x60;certificate&#x60;, &#x60;http&#x60;. Other values can be added. | 
**id** | **str** | The ID of the supporting record, when it has one. | 
**key** | **str** | The key of the supporting record, when it has one (for example a seed title). | 
**service_info_id** | **str** | The ID of the service information record of the certificate, when known. | 

## Example

```python
from watchtowr_api_sdk.models.client_discovery_reason_evidence import ClientDiscoveryReasonEvidence

# TODO update the JSON string below
json = "{}"
# create an instance of ClientDiscoveryReasonEvidence from a JSON string
client_discovery_reason_evidence_instance = ClientDiscoveryReasonEvidence.from_json(json)
# print the JSON string representation of the object
print(ClientDiscoveryReasonEvidence.to_json())

# convert the object into a dict
client_discovery_reason_evidence_dict = client_discovery_reason_evidence_instance.to_dict()
# create an instance of ClientDiscoveryReasonEvidence from a dict
client_discovery_reason_evidence_from_dict = ClientDiscoveryReasonEvidence.from_dict(client_discovery_reason_evidence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


