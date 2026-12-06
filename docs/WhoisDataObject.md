# WhoisDataObject


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org** | **str** | Organization of the registrant. | [optional] 
**city** | **str** | City of the registrant. | [optional] 
**name** | **str** | Name of the registrant. | [optional] 
**state** | **str** | State or province of the registrant. | [optional] 
**dnssec** | [**WhoisDataObjectDnssec**](WhoisDataObjectDnssec.md) |  | [optional] 
**emails** | [**WhoisDataObjectEmails**](WhoisDataObjectEmails.md) |  | [optional] 
**status** | [**WhoisDataObjectStatus**](WhoisDataObjectStatus.md) |  | [optional] 
**address** | **str** | Street address of the registrant. | [optional] 
**country** | **str** | Country of the registrant. | [optional] 
**zipcode** | **str** | Postal code of the registrant. | [optional] 
**registrar** | **str** | Registrar of the domain. | [optional] 
**domain_name** | **str** | Domain name. | [optional] 
**name_servers** | [**WhoisDataObjectNameServers**](WhoisDataObjectNameServers.md) |  | [optional] 
**referral_url** | **str** | Referral URL of the registrar. | [optional] 
**whois_server** | **str** | WHOIS server of the registrar. | [optional] 
**creation_date** | [**WhoisDataObjectCreationDate**](WhoisDataObjectCreationDate.md) |  | [optional] 
**expiration_date** | [**WhoisDataObjectExpirationDate**](WhoisDataObjectExpirationDate.md) |  | [optional] 
**message** | **str** | Explains why no WHOIS record is present. When set, it is the only field returned. | [optional] 

## Example

```python
from watchtowr_api_sdk.models.whois_data_object import WhoisDataObject

# TODO update the JSON string below
json = "{}"
# create an instance of WhoisDataObject from a JSON string
whois_data_object_instance = WhoisDataObject.from_json(json)
# print the JSON string representation of the object
print(WhoisDataObject.to_json())

# convert the object into a dict
whois_data_object_dict = whois_data_object_instance.to_dict()
# create an instance of WhoisDataObject from a dict
whois_data_object_from_dict = WhoisDataObject.from_dict(whois_data_object_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


