# watchtowr_api_sdk.CompromisedEndpointsApi

All URIs are relative to *https://your-tenant-id.sg.client.watchtowr.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_compromised_endpoint_details**](CompromisedEndpointsApi.md#get_compromised_endpoint_details) | **GET** /api/client/compromised-endpoints/show/{id} | Get Compromised Endpoint Details
[**get_compromised_endpoints_summary**](CompromisedEndpointsApi.md#get_compromised_endpoints_summary) | **GET** /api/client/compromised-endpoints/summary | Get Compromised Endpoints Summary
[**get_list_compromised_endpoint_harvested_credentials**](CompromisedEndpointsApi.md#get_list_compromised_endpoint_harvested_credentials) | **GET** /api/client/compromised-endpoints/show/{id}/harvested-credentials | List Harvested Credentials
[**get_list_compromised_endpoints**](CompromisedEndpointsApi.md#get_list_compromised_endpoints) | **GET** /api/client/compromised-endpoints/list | List Compromised Endpoints
[**update_compromised_endpoint_status**](CompromisedEndpointsApi.md#update_compromised_endpoint_status) | **PUT** /api/client/compromised-endpoints/update-status/{id} | Update Compromised Endpoint Status


# **get_compromised_endpoint_details**
> ClientCompromisedEndpointDetailsData get_compromised_endpoint_details(id)

Get Compromised Endpoint Details

Get the details of a specific compromised endpoint. The values that come from its credential attempt logs are null when the caller cannot view credential attempt logs.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.client_compromised_endpoint_details_data import ClientCompromisedEndpointDetailsData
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
    api_instance = watchtowr_api_sdk.CompromisedEndpointsApi(api_client)
    id = 56 # int | The ID of the compromised endpoint to retrieve.

    try:
        # Get Compromised Endpoint Details
        api_response = api_instance.get_compromised_endpoint_details(id)
        print("The response of CompromisedEndpointsApi->get_compromised_endpoint_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompromisedEndpointsApi->get_compromised_endpoint_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The ID of the compromised endpoint to retrieve. | 

### Return type

[**ClientCompromisedEndpointDetailsData**](ClientCompromisedEndpointDetailsData.md)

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

# **get_compromised_endpoints_summary**
> ClientCompromisedEndpointSummaryData get_compromised_endpoints_summary()

Get Compromised Endpoints Summary

Get the totals of the compromised endpoints and their breakdown by country, stealer family, operating system and status.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.client_compromised_endpoint_summary_data import ClientCompromisedEndpointSummaryData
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
    api_instance = watchtowr_api_sdk.CompromisedEndpointsApi(api_client)

    try:
        # Get Compromised Endpoints Summary
        api_response = api_instance.get_compromised_endpoints_summary()
        print("The response of CompromisedEndpointsApi->get_compromised_endpoints_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompromisedEndpointsApi->get_compromised_endpoints_summary: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ClientCompromisedEndpointSummaryData**](ClientCompromisedEndpointSummaryData.md)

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

# **get_list_compromised_endpoint_harvested_credentials**
> PaginatedClientCompromisedEndpointHarvestedCredentials get_list_compromised_endpoint_harvested_credentials(id, page=page, page_size=page_size, query=query, usernames=usernames, sort_by=sort_by, sort_order=sort_order)

List Harvested Credentials

List paginated harvested credentials for a specified compromised endpoint.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.paginated_client_compromised_endpoint_harvested_credentials import PaginatedClientCompromisedEndpointHarvestedCredentials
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
    api_instance = watchtowr_api_sdk.CompromisedEndpointsApi(api_client)
    id = 56 # int | Compromised endpoint ID
    page = 1 # float | Page number (optional) (default to 1)
    page_size = 10 # float | Number of items per page (optional) (default to 10)
    query = 'query_example' # str | Filter by username or URL (partial matching) (optional)
    usernames = ['usernames_example'] # List[str] | Filter by usernames (optional)
    sort_by = username # str | Sort by field (optional) (default to username)
    sort_order = DESC # str | Sort order (optional) (default to DESC)

    try:
        # List Harvested Credentials
        api_response = api_instance.get_list_compromised_endpoint_harvested_credentials(id, page=page, page_size=page_size, query=query, usernames=usernames, sort_by=sort_by, sort_order=sort_order)
        print("The response of CompromisedEndpointsApi->get_list_compromised_endpoint_harvested_credentials:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompromisedEndpointsApi->get_list_compromised_endpoint_harvested_credentials: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Compromised endpoint ID | 
 **page** | **float**| Page number | [optional] [default to 1]
 **page_size** | **float**| Number of items per page | [optional] [default to 10]
 **query** | **str**| Filter by username or URL (partial matching) | [optional] 
 **usernames** | [**List[str]**](str.md)| Filter by usernames | [optional] 
 **sort_by** | **str**| Sort by field | [optional] [default to username]
 **sort_order** | **str**| Sort order | [optional] [default to DESC]

### Return type

[**PaginatedClientCompromisedEndpointHarvestedCredentials**](PaginatedClientCompromisedEndpointHarvestedCredentials.md)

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
**404** | Compromised endpoint not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_list_compromised_endpoints**
> PaginatedClientCompromisedEndpoint get_list_compromised_endpoints(page=page, page_size=page_size, query=query, stealer_families=stealer_families, operating_systems=operating_systems, countries=countries, statuses=statuses, compromised_from=compromised_from, compromised_to=compromised_to, created_from=created_from, created_to=created_to, sort_by=sort_by, sort_order=sort_order)

List Compromised Endpoints

List all discovered compromised endpoints from data breaches and stealer malware, ordered by date compromised.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.paginated_client_compromised_endpoint import PaginatedClientCompromisedEndpoint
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
    api_instance = watchtowr_api_sdk.CompromisedEndpointsApi(api_client)
    page = 1 # float | Page number (optional) (default to 1)
    page_size = 10 # float | Number of items per page (optional) (default to 10)
    query = 'query_example' # str | Filter by hostname or IP address (supports partial matching) (optional)
    stealer_families = ['stealer_families_example'] # List[str] | Filter by stealer families (optional)
    operating_systems = ['operating_systems_example'] # List[str] | Filter by operating systems (optional)
    countries = ['countries_example'] # List[str] | The ISO 3166-1 alpha-2 country codes to filter by. (optional)
    statuses = ['statuses_example'] # List[str] | Filter by statuses (optional)
    compromised_from = '2022-02-22T22:00:00.000Z' # str | Filter compromised endpoints compromised after a given date and time. (optional)
    compromised_to = '2022-02-23T22:00:00.000Z' # str | Filter compromised endpoints compromised before a given date and time. (optional)
    created_from = '2022-02-22T22:00:00.000Z' # str | Filter compromised endpoints created after a given date and time. (optional)
    created_to = '2022-02-23T22:00:00.000Z' # str | Filter compromised endpoints created before a given date and time. (optional)
    sort_by = date_compromised # str | Sort by field (optional) (default to date_compromised)
    sort_order = DESC # str | Sort order (optional) (default to DESC)

    try:
        # List Compromised Endpoints
        api_response = api_instance.get_list_compromised_endpoints(page=page, page_size=page_size, query=query, stealer_families=stealer_families, operating_systems=operating_systems, countries=countries, statuses=statuses, compromised_from=compromised_from, compromised_to=compromised_to, created_from=created_from, created_to=created_to, sort_by=sort_by, sort_order=sort_order)
        print("The response of CompromisedEndpointsApi->get_list_compromised_endpoints:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompromisedEndpointsApi->get_list_compromised_endpoints: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float**| Page number | [optional] [default to 1]
 **page_size** | **float**| Number of items per page | [optional] [default to 10]
 **query** | **str**| Filter by hostname or IP address (supports partial matching) | [optional] 
 **stealer_families** | [**List[str]**](str.md)| Filter by stealer families | [optional] 
 **operating_systems** | [**List[str]**](str.md)| Filter by operating systems | [optional] 
 **countries** | [**List[str]**](str.md)| The ISO 3166-1 alpha-2 country codes to filter by. | [optional] 
 **statuses** | [**List[str]**](str.md)| Filter by statuses | [optional] 
 **compromised_from** | **str**| Filter compromised endpoints compromised after a given date and time. | [optional] 
 **compromised_to** | **str**| Filter compromised endpoints compromised before a given date and time. | [optional] 
 **created_from** | **str**| Filter compromised endpoints created after a given date and time. | [optional] 
 **created_to** | **str**| Filter compromised endpoints created before a given date and time. | [optional] 
 **sort_by** | **str**| Sort by field | [optional] [default to date_compromised]
 **sort_order** | **str**| Sort order | [optional] [default to DESC]

### Return type

[**PaginatedClientCompromisedEndpoint**](PaginatedClientCompromisedEndpoint.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_compromised_endpoint_status**
> ClientCompromisedEndpointDetailsData update_compromised_endpoint_status(id, update_client_compromised_endpoint_status_dto)

Update Compromised Endpoint Status

Update the status of a specific compromised endpoint.

### Example

* Bearer (API_TOKEN) Authentication (bearer):

```python
import watchtowr_api_sdk
from watchtowr_api_sdk.models.client_compromised_endpoint_details_data import ClientCompromisedEndpointDetailsData
from watchtowr_api_sdk.models.update_client_compromised_endpoint_status_dto import UpdateClientCompromisedEndpointStatusDto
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
    api_instance = watchtowr_api_sdk.CompromisedEndpointsApi(api_client)
    id = 56 # int | The ID of the compromised endpoint to update.
    update_client_compromised_endpoint_status_dto = watchtowr_api_sdk.UpdateClientCompromisedEndpointStatusDto() # UpdateClientCompromisedEndpointStatusDto | 

    try:
        # Update Compromised Endpoint Status
        api_response = api_instance.update_compromised_endpoint_status(id, update_client_compromised_endpoint_status_dto)
        print("The response of CompromisedEndpointsApi->update_compromised_endpoint_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompromisedEndpointsApi->update_compromised_endpoint_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The ID of the compromised endpoint to update. | 
 **update_client_compromised_endpoint_status_dto** | [**UpdateClientCompromisedEndpointStatusDto**](UpdateClientCompromisedEndpointStatusDto.md)|  | 

### Return type

[**ClientCompromisedEndpointDetailsData**](ClientCompromisedEndpointDetailsData.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

