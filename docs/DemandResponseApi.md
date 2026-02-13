# energyatit.DemandResponseApi

All URIs are relative to *https://energyatit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_dr_events_active_get**](DemandResponseApi.md#api_v1_dr_events_active_get) | **GET** /api/v1/dr/events/active | Active DR events
[**api_v1_dr_events_event_id_dispatch_post**](DemandResponseApi.md#api_v1_dr_events_event_id_dispatch_post) | **POST** /api/v1/dr/events/{eventId}/dispatch | Execute DR dispatch
[**api_v1_dr_events_event_id_get**](DemandResponseApi.md#api_v1_dr_events_event_id_get) | **GET** /api/v1/dr/events/{eventId} | Get DR event
[**api_v1_dr_events_event_id_measure_post**](DemandResponseApi.md#api_v1_dr_events_event_id_measure_post) | **POST** /api/v1/dr/events/{eventId}/measure | Trigger M&amp;V
[**api_v1_dr_events_event_id_settle_post**](DemandResponseApi.md#api_v1_dr_events_event_id_settle_post) | **POST** /api/v1/dr/events/{eventId}/settle | Settle DR event
[**api_v1_dr_events_event_id_status_patch**](DemandResponseApi.md#api_v1_dr_events_event_id_status_patch) | **PATCH** /api/v1/dr/events/{eventId}/status | Update DR event status
[**api_v1_dr_events_get**](DemandResponseApi.md#api_v1_dr_events_get) | **GET** /api/v1/dr/events | List DR events
[**api_v1_dr_events_post**](DemandResponseApi.md#api_v1_dr_events_post) | **POST** /api/v1/dr/events | Create DR event
[**api_v1_dr_summary_facility_id_get**](DemandResponseApi.md#api_v1_dr_summary_facility_id_get) | **GET** /api/v1/dr/summary/{facilityId} | DR summary


# **api_v1_dr_events_active_get**
> ApiAuthLoginPost200Response api_v1_dr_events_active_get()

Active DR events

Get currently active DR events.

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
    api_instance = energyatit.DemandResponseApi(api_client)

    try:
        # Active DR events
        api_response = api_instance.api_v1_dr_events_active_get()
        print("The response of DemandResponseApi->api_v1_dr_events_active_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_active_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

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

# **api_v1_dr_events_event_id_dispatch_post**
> ApiAuthLoginPost200Response api_v1_dr_events_event_id_dispatch_post(event_id)

Execute DR dispatch

Generate allocation plan and dispatch to subsystems. Operator+ required.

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
    api_instance = energyatit.DemandResponseApi(api_client)
    event_id = 'event_id_example' # str | 

    try:
        # Execute DR dispatch
        api_response = api_instance.api_v1_dr_events_event_id_dispatch_post(event_id)
        print("The response of DemandResponseApi->api_v1_dr_events_event_id_dispatch_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_event_id_dispatch_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_id** | **str**|  | 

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

# **api_v1_dr_events_event_id_get**
> ApiAuthLoginPost200Response api_v1_dr_events_event_id_get(event_id)

Get DR event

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
    api_instance = energyatit.DemandResponseApi(api_client)
    event_id = 'event_id_example' # str | 

    try:
        # Get DR event
        api_response = api_instance.api_v1_dr_events_event_id_get(event_id)
        print("The response of DemandResponseApi->api_v1_dr_events_event_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_event_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_id** | **str**|  | 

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

# **api_v1_dr_events_event_id_measure_post**
> ApiAuthLoginPost200Response api_v1_dr_events_event_id_measure_post(event_id)

Trigger M&V

Measure and verify DR response. Operator+ required.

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
    api_instance = energyatit.DemandResponseApi(api_client)
    event_id = 'event_id_example' # str | 

    try:
        # Trigger M&V
        api_response = api_instance.api_v1_dr_events_event_id_measure_post(event_id)
        print("The response of DemandResponseApi->api_v1_dr_events_event_id_measure_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_event_id_measure_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_id** | **str**|  | 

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

# **api_v1_dr_events_event_id_settle_post**
> ApiAuthLoginPost200Response api_v1_dr_events_event_id_settle_post(event_id)

Settle DR event

Create attested carbon settlement for event. Operator+ required.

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
    api_instance = energyatit.DemandResponseApi(api_client)
    event_id = 'event_id_example' # str | 

    try:
        # Settle DR event
        api_response = api_instance.api_v1_dr_events_event_id_settle_post(event_id)
        print("The response of DemandResponseApi->api_v1_dr_events_event_id_settle_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_event_id_settle_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_id** | **str**|  | 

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

# **api_v1_dr_events_event_id_status_patch**
> ApiAuthLoginPost200Response api_v1_dr_events_event_id_status_patch(event_id, api_v1_dr_events_event_id_status_patch_request)

Update DR event status

Transition event status. Operator+ required.

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_v1_dr_events_event_id_status_patch_request import ApiV1DrEventsEventIdStatusPatchRequest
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
    api_instance = energyatit.DemandResponseApi(api_client)
    event_id = 'event_id_example' # str | 
    api_v1_dr_events_event_id_status_patch_request = energyatit.ApiV1DrEventsEventIdStatusPatchRequest() # ApiV1DrEventsEventIdStatusPatchRequest | 

    try:
        # Update DR event status
        api_response = api_instance.api_v1_dr_events_event_id_status_patch(event_id, api_v1_dr_events_event_id_status_patch_request)
        print("The response of DemandResponseApi->api_v1_dr_events_event_id_status_patch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_event_id_status_patch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_id** | **str**|  | 
 **api_v1_dr_events_event_id_status_patch_request** | [**ApiV1DrEventsEventIdStatusPatchRequest**](ApiV1DrEventsEventIdStatusPatchRequest.md)|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_dr_events_get**
> ApiAuthLoginPost200Response api_v1_dr_events_get(facility_id=facility_id, status=status, start=start, end=end)

List DR events

List DR events with optional filters. Viewer+ required.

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
    api_instance = energyatit.DemandResponseApi(api_client)
    facility_id = 'facility_id_example' # str |  (optional)
    status = 'status_example' # str |  (optional)
    start = 'start_example' # str |  (optional)
    end = 'end_example' # str |  (optional)

    try:
        # List DR events
        api_response = api_instance.api_v1_dr_events_get(facility_id=facility_id, status=status, start=start, end=end)
        print("The response of DemandResponseApi->api_v1_dr_events_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **facility_id** | **str**|  | [optional] 
 **status** | **str**|  | [optional] 
 **start** | **str**|  | [optional] 
 **end** | **str**|  | [optional] 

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

# **api_v1_dr_events_post**
> ApiAuthLoginPost200Response api_v1_dr_events_post(api_v1_dr_events_post_request)

Create DR event

Create a new demand response event. Operator+ required.

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_v1_dr_events_post_request import ApiV1DrEventsPostRequest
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
    api_instance = energyatit.DemandResponseApi(api_client)
    api_v1_dr_events_post_request = energyatit.ApiV1DrEventsPostRequest() # ApiV1DrEventsPostRequest | 

    try:
        # Create DR event
        api_response = api_instance.api_v1_dr_events_post(api_v1_dr_events_post_request)
        print("The response of DemandResponseApi->api_v1_dr_events_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_events_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_v1_dr_events_post_request** | [**ApiV1DrEventsPostRequest**](ApiV1DrEventsPostRequest.md)|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_v1_dr_summary_facility_id_get**
> ApiAuthLoginPost200Response api_v1_dr_summary_facility_id_get(facility_id)

DR summary

Demand response stats for a facility.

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
    api_instance = energyatit.DemandResponseApi(api_client)
    facility_id = 'facility_id_example' # str | 

    try:
        # DR summary
        api_response = api_instance.api_v1_dr_summary_facility_id_get(facility_id)
        print("The response of DemandResponseApi->api_v1_dr_summary_facility_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DemandResponseApi->api_v1_dr_summary_facility_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **facility_id** | **str**|  | 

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

