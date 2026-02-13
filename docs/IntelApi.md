# energyatit.IntelApi

All URIs are relative to *https://energyatit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_intel_assets_id_score_get**](IntelApi.md#api_v1_intel_assets_id_score_get) | **GET** /api/v1/intel/assets/{id}/score | Asset reliability score
[**api_v1_intel_fleet_fleet_id_get**](IntelApi.md#api_v1_intel_fleet_fleet_id_get) | **GET** /api/v1/intel/fleet/{fleetId} | Fleet intelligence
[**api_v1_intel_grid_region_capacity_get**](IntelApi.md#api_v1_intel_grid_region_capacity_get) | **GET** /api/v1/intel/grid/{region}/capacity | Grid capacity
[**api_v1_intel_grid_region_trends_get**](IntelApi.md#api_v1_intel_grid_region_trends_get) | **GET** /api/v1/intel/grid/{region}/trends | Grid trends
[**api_v1_intel_sites_id_score_get**](IntelApi.md#api_v1_intel_sites_id_score_get) | **GET** /api/v1/intel/sites/{id}/score | Site reliability score


# **api_v1_intel_assets_id_score_get**
> ApiAuthLoginPost200Response api_v1_intel_assets_id_score_get(id)

Asset reliability score

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://energyatit.com
# See configuration.py for a list of all supported configuration parameters.
configuration = energyatit.Configuration(
    host = "https://energyatit.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Configure Bearer authorization (JWT): BearerAuth
configuration = energyatit.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.IntelApi(api_client)
    id = 'id_example' # str | 

    try:
        # Asset reliability score
        api_response = api_instance.api_v1_intel_assets_id_score_get(id)
        print("The response of IntelApi->api_v1_intel_assets_id_score_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntelApi->api_v1_intel_assets_id_score_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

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

# **api_v1_intel_fleet_fleet_id_get**
> ApiAuthLoginPost200Response api_v1_intel_fleet_fleet_id_get(fleet_id)

Fleet intelligence

Fleet-level intelligence: carbon summary, predictions, recommendations, EV fleet stats.

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://energyatit.com
# See configuration.py for a list of all supported configuration parameters.
configuration = energyatit.Configuration(
    host = "https://energyatit.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Configure Bearer authorization (JWT): BearerAuth
configuration = energyatit.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.IntelApi(api_client)
    fleet_id = 'fleet_id_example' # str | Fleet UUID

    try:
        # Fleet intelligence
        api_response = api_instance.api_v1_intel_fleet_fleet_id_get(fleet_id)
        print("The response of IntelApi->api_v1_intel_fleet_fleet_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntelApi->api_v1_intel_fleet_fleet_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fleet_id** | **str**| Fleet UUID | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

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

# **api_v1_intel_grid_region_capacity_get**
> ApiAuthLoginPost200Response api_v1_intel_grid_region_capacity_get(region)

Grid capacity

Current grid capacity for a region.

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://energyatit.com
# See configuration.py for a list of all supported configuration parameters.
configuration = energyatit.Configuration(
    host = "https://energyatit.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Configure Bearer authorization (JWT): BearerAuth
configuration = energyatit.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.IntelApi(api_client)
    region = 'region_example' # str | 

    try:
        # Grid capacity
        api_response = api_instance.api_v1_intel_grid_region_capacity_get(region)
        print("The response of IntelApi->api_v1_intel_grid_region_capacity_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntelApi->api_v1_intel_grid_region_capacity_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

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

# **api_v1_intel_grid_region_trends_get**
> ApiAuthLoginPost200Response api_v1_intel_grid_region_trends_get(region)

Grid trends

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://energyatit.com
# See configuration.py for a list of all supported configuration parameters.
configuration = energyatit.Configuration(
    host = "https://energyatit.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Configure Bearer authorization (JWT): BearerAuth
configuration = energyatit.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.IntelApi(api_client)
    region = 'region_example' # str | 

    try:
        # Grid trends
        api_response = api_instance.api_v1_intel_grid_region_trends_get(region)
        print("The response of IntelApi->api_v1_intel_grid_region_trends_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntelApi->api_v1_intel_grid_region_trends_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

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

# **api_v1_intel_sites_id_score_get**
> ApiAuthLoginPost200Response api_v1_intel_sites_id_score_get(id)

Site reliability score

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://energyatit.com
# See configuration.py for a list of all supported configuration parameters.
configuration = energyatit.Configuration(
    host = "https://energyatit.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Configure Bearer authorization (JWT): BearerAuth
configuration = energyatit.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.IntelApi(api_client)
    id = 'id_example' # str | 

    try:
        # Site reliability score
        api_response = api_instance.api_v1_intel_sites_id_score_get(id)
        print("The response of IntelApi->api_v1_intel_sites_id_score_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IntelApi->api_v1_intel_sites_id_score_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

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

