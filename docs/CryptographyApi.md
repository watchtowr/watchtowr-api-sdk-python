# watchtowr_api_sdk.CryptographyApi

All URIs are relative to *https://your-tenant-id.sg.client.watchtowr.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_cryptography_summary**](CryptographyApi.md#get_cryptography_summary) | **GET** /api/client/cryptography/summary | Get Cryptography Summary
[**get_list_cryptography_algorithms**](CryptographyApi.md#get_list_cryptography_algorithms) | **GET** /api/client/cryptography/algorithms | List Cryptographic Algorithms
[**get_list_cryptography_services**](CryptographyApi.md#get_list_cryptography_services) | **GET** /api/client/cryptography/services | List TLS Services


# **get_cryptography_summary**
> CryptographySummaryResponse get_cryptography_summary(business_unit_ids=business_unit_ids, trend_start_date=trend_start_date, trend_end_date=trend_end_date)

Get Cryptography Summary

Get the number of TLS services for each quantum status and for each status against the attacks of today, the daily history of the quantum status numbers for the full organization, and the rule set that gives the ratings.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.cryptography_summary_response import CryptographySummaryResponse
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
    api_instance = watchtowr_api_sdk.CryptographyApi(api_client)
    business_unit_ids = '1,2,3' # str | Count only the services of a list of comma-separated business unit IDs. Each ID must be a positive integer. The trend is not available with this filter. (optional)
    trend_start_date = '2026-01-01T00:00:00.000Z' # str | The first day of the trend. If the trendStartDate field is not specified, it defaults to 30 days before the last day. (optional)
    trend_end_date = '2026-01-31T00:00:00.000Z' # str | The last day of the trend. If the trendEndDate field is not specified, it defaults to today. (optional)

    try:
        # Get Cryptography Summary
        api_response = api_instance.get_cryptography_summary(business_unit_ids=business_unit_ids, trend_start_date=trend_start_date, trend_end_date=trend_end_date)
        print("The response of CryptographyApi->get_cryptography_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CryptographyApi->get_cryptography_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **business_unit_ids** | **str**| Count only the services of a list of comma-separated business unit IDs. Each ID must be a positive integer. The trend is not available with this filter. | [optional] 
 **trend_start_date** | **str**| The first day of the trend. If the trendStartDate field is not specified, it defaults to 30 days before the last day. | [optional] 
 **trend_end_date** | **str**| The last day of the trend. If the trendEndDate field is not specified, it defaults to today. | [optional] 

### Return type

[**CryptographySummaryResponse**](CryptographySummaryResponse.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_list_cryptography_algorithms**
> PaginatedCryptographyAlgorithms get_list_cryptography_algorithms(page=page, page_size=page_size, search=search, kinds=kinds, quantum_verdicts=quantum_verdicts, today_statuses=today_statuses, business_unit_ids=business_unit_ids, sort_by=sort_by, order_by=order_by)

List Cryptographic Algorithms

List the protocol versions, cipher suites and key exchange groups that TLS services use, and the signature algorithms and key types that certificates use, each with its quantum verdict, its status against the attacks of today and the number of services or certificates that use it.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.paginated_cryptography_algorithms import PaginatedCryptographyAlgorithms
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
    api_instance = watchtowr_api_sdk.CryptographyApi(api_client)
    page = 1 # float | The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. (optional)
    page_size = 10 # float | The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. (optional)
    search = 'aes' # str | Search algorithms by a part of their name. Only letters and digits count, without regard to case. (optional)
    kinds = 'cipherSuite,keyExchange' # str | Filter algorithms by a list of comma-separated kinds. Possible values: protocolVersion, cipherSuite, keyExchange, signatureAlgorithm, publicKeyType. (optional)
    quantum_verdicts = 'QUANTUM_VULNERABLE' # str | Filter algorithms by a list of comma-separated quantum verdicts. Possible values: QUANTUM_SAFE, QUANTUM_VULNERABLE, NOT_AFFECTED. (optional)
    today_statuses = 'DISALLOWED,DEPRECATED' # str | Filter algorithms by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE. (optional)
    business_unit_ids = '1,2,3' # str | Count only the services and the certificates of a list of comma-separated business unit IDs. Each ID must be a positive integer. (optional)
    sort_by = AMOUNT # str | Sort results by the given field. (optional) (default to AMOUNT)
    order_by = DESC # str | The direction of the sort. (optional) (default to DESC)

    try:
        # List Cryptographic Algorithms
        api_response = api_instance.get_list_cryptography_algorithms(page=page, page_size=page_size, search=search, kinds=kinds, quantum_verdicts=quantum_verdicts, today_statuses=today_statuses, business_unit_ids=business_unit_ids, sort_by=sort_by, order_by=order_by)
        print("The response of CryptographyApi->get_list_cryptography_algorithms:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CryptographyApi->get_list_cryptography_algorithms: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float**| The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. | [optional] 
 **page_size** | **float**| The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. | [optional] 
 **search** | **str**| Search algorithms by a part of their name. Only letters and digits count, without regard to case. | [optional] 
 **kinds** | **str**| Filter algorithms by a list of comma-separated kinds. Possible values: protocolVersion, cipherSuite, keyExchange, signatureAlgorithm, publicKeyType. | [optional] 
 **quantum_verdicts** | **str**| Filter algorithms by a list of comma-separated quantum verdicts. Possible values: QUANTUM_SAFE, QUANTUM_VULNERABLE, NOT_AFFECTED. | [optional] 
 **today_statuses** | **str**| Filter algorithms by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE. | [optional] 
 **business_unit_ids** | **str**| Count only the services and the certificates of a list of comma-separated business unit IDs. Each ID must be a positive integer. | [optional] 
 **sort_by** | **str**| Sort results by the given field. | [optional] [default to AMOUNT]
 **order_by** | **str**| The direction of the sort. | [optional] [default to DESC]

### Return type

[**PaginatedCryptographyAlgorithms**](PaginatedCryptographyAlgorithms.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_list_cryptography_services**
> PaginatedCryptographyServices get_list_cryptography_services(page=page, page_size=page_size, search=search, quantum_statuses=quantum_statuses, today_statuses=today_statuses, supported_protocol_versions=supported_protocol_versions, business_unit_ids=business_unit_ids, sort_by=sort_by, order_by=order_by)

List TLS Services

List the services that have a TLS configuration on record, each with a summary of its TLS configuration, its quantum status and its status against the attacks of today.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.paginated_cryptography_services import PaginatedCryptographyServices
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
    api_instance = watchtowr_api_sdk.CryptographyApi(api_client)
    page = 1 # float | The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. (optional)
    page_size = 10 # float | The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. (optional)
    search = 'example.com' # str | Search services by the IP address or the hostname of their asset. (optional)
    quantum_statuses = 'QUANTUM_VULNERABLE,NO_TLS_1_3' # str | Filter services by a list of comma-separated quantum statuses. Possible values: QUANTUM_READY, QUANTUM_SAFE_KEY_EXCHANGE, POST_QUANTUM_NOT_PREFERRED, QUANTUM_VULNERABLE, NO_TLS_1_3, NOT_ASSESSED. (optional)
    today_statuses = 'DISALLOWED,DEPRECATED' # str | Filter services by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE, NOT_ASSESSED. (optional)
    supported_protocol_versions = 'tls10,tls11' # str | Filter services that accept one or more of a list of comma-separated protocol versions. Possible values: ssl2, ssl3, tls10, tls11, tls12, tls13. (optional)
    business_unit_ids = '1,2,3' # str | Filter services by a list of comma-separated business unit IDs they're related to. Each ID must be a positive integer. (optional)
    sort_by = last_seen # str | Sort results by the given field. (optional) (default to last_seen)
    order_by = DESC # str | The direction of the sort. (optional) (default to DESC)

    try:
        # List TLS Services
        api_response = api_instance.get_list_cryptography_services(page=page, page_size=page_size, search=search, quantum_statuses=quantum_statuses, today_statuses=today_statuses, supported_protocol_versions=supported_protocol_versions, business_unit_ids=business_unit_ids, sort_by=sort_by, order_by=order_by)
        print("The response of CryptographyApi->get_list_cryptography_services:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CryptographyApi->get_list_cryptography_services: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float**| The page number for paginated results. If the page field is not provided in the request, it defaults to 1, which corresponds to the first page of results. | [optional] 
 **page_size** | **float**| The number of items to be included on each page of paginated results. If the pageSize field is not specified, it defaults to 10. The minimum for pageSize is 1 and the maximum is 30. | [optional] 
 **search** | **str**| Search services by the IP address or the hostname of their asset. | [optional] 
 **quantum_statuses** | **str**| Filter services by a list of comma-separated quantum statuses. Possible values: QUANTUM_READY, QUANTUM_SAFE_KEY_EXCHANGE, POST_QUANTUM_NOT_PREFERRED, QUANTUM_VULNERABLE, NO_TLS_1_3, NOT_ASSESSED. | [optional] 
 **today_statuses** | **str**| Filter services by a list of comma-separated statuses against the attacks of today. Possible values: DISALLOWED, DEPRECATED, ACCEPTABLE, NOT_ASSESSED. | [optional] 
 **supported_protocol_versions** | **str**| Filter services that accept one or more of a list of comma-separated protocol versions. Possible values: ssl2, ssl3, tls10, tls11, tls12, tls13. | [optional] 
 **business_unit_ids** | **str**| Filter services by a list of comma-separated business unit IDs they&#39;re related to. Each ID must be a positive integer. | [optional] 
 **sort_by** | **str**| Sort results by the given field. | [optional] [default to last_seen]
 **order_by** | **str**| The direction of the sort. | [optional] [default to DESC]

### Return type

[**PaginatedCryptographyServices**](PaginatedCryptographyServices.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

