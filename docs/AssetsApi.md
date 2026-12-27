# watchtowr_api_sdk.AssetsApi

All URIs are relative to *https://your-tenant-id.sg.client.watchtowr.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_asset_discovery_reason**](AssetsApi.md#get_asset_discovery_reason) | **GET** /api/client/assets/{assetType}/show/{id}/discovery-reason | Get Asset Discovery Reason


# **get_asset_discovery_reason**
> ClientDiscoveryReasonInfo get_asset_discovery_reason(id, asset_type)

Get Asset Discovery Reason

Get the structured discovery reason of an asset: how the asset was found (technique and sub-technique), the value that led to it, the platform when known, and the supporting record.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.client_discovery_reason_info import ClientDiscoveryReasonInfo
from watchtowr_api_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://your-tenant-id.sg.client.watchtowr.io
# See configuration.py for a list of all supported configuration parameters.
configuration = watchtowr_api_sdk.Configuration(
    host = "https://your-tenant-id.sg.client.watchtowr.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API_TOKEN): bearer
configuration = watchtowr_api_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with watchtowr_api_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = watchtowr_api_sdk.AssetsApi(api_client)
    id = 56 # int | The asset ID.
    asset_type = 'asset_type_example' # str | The type of the asset.

    try:
        # Get Asset Discovery Reason
        api_response = api_instance.get_asset_discovery_reason(id, asset_type)
        print("The response of AssetsApi->get_asset_discovery_reason:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AssetsApi->get_asset_discovery_reason: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The asset ID. | 
 **asset_type** | **str**| The type of the asset. | 

### Return type

[**ClientDiscoveryReasonInfo**](ClientDiscoveryReasonInfo.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

