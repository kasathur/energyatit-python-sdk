# energyatit.CarbonAttestationApi

All URIs are relative to *https://energyatit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_carbon_certificate_facility_id_get**](CarbonAttestationApi.md#api_v1_carbon_certificate_facility_id_get) | **GET** /api/v1/carbon/certificate/{facilityId} | Generate certificate
[**api_v1_carbon_record_post**](CarbonAttestationApi.md#api_v1_carbon_record_post) | **POST** /api/v1/carbon/record | Create carbon record
[**api_v1_carbon_records_facility_id_get**](CarbonAttestationApi.md#api_v1_carbon_records_facility_id_get) | **GET** /api/v1/carbon/records/{facilityId} | List carbon records
[**api_v1_carbon_summary_facility_id_get**](CarbonAttestationApi.md#api_v1_carbon_summary_facility_id_get) | **GET** /api/v1/carbon/summary/{facilityId} | Carbon summary
[**api_v1_carbon_verify_meter_id_get**](CarbonAttestationApi.md#api_v1_carbon_verify_meter_id_get) | **GET** /api/v1/carbon/verify/{meterId} | Verify hash chain


# **api_v1_carbon_certificate_facility_id_get**
> ApiAuthLoginPost200Response api_v1_carbon_certificate_facility_id_get(facility_id, start, end, format=format)

Generate certificate

Generate carbon certificate (JSON or PDF).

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
    api_instance = energyatit.CarbonAttestationApi(api_client)
    facility_id = 'facility_id_example' # str | 
    start = 'start_example' # str | 
    end = 'end_example' # str | 
    format = 'format_example' # str |  (optional)

    try:
        # Generate certificate
        api_response = api_instance.api_v1_carbon_certificate_facility_id_get(facility_id, start, end, format=format)
        print("The response of CarbonAttestationApi->api_v1_carbon_certificate_facility_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CarbonAttestationApi->api_v1_carbon_certificate_facility_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **facility_id** | **str**|  | 
 **start** | **str**|  | 
 **end** | **str**|  | 
 **format** | **str**|  | [optional] 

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

# **api_v1_carbon_record_post**
> ApiAuthLoginPost200Response api_v1_carbon_record_post(api_v1_carbon_record_post_request)

Create carbon record

Append a carbon attestation record to the hash chain. Operator+ required.

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_v1_carbon_record_post_request import ApiV1CarbonRecordPostRequest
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
    api_instance = energyatit.CarbonAttestationApi(api_client)
    api_v1_carbon_record_post_request = energyatit.ApiV1CarbonRecordPostRequest() # ApiV1CarbonRecordPostRequest | 

    try:
        # Create carbon record
        api_response = api_instance.api_v1_carbon_record_post(api_v1_carbon_record_post_request)
        print("The response of CarbonAttestationApi->api_v1_carbon_record_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CarbonAttestationApi->api_v1_carbon_record_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_v1_carbon_record_post_request** | [**ApiV1CarbonRecordPostRequest**](ApiV1CarbonRecordPostRequest.md)|  | 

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

# **api_v1_carbon_records_facility_id_get**
> ApiAuthLoginPost200Response api_v1_carbon_records_facility_id_get(facility_id, start=start, end=end, page=page, limit=limit)

List carbon records

Get carbon records for a facility. Viewer+ required.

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
    api_instance = energyatit.CarbonAttestationApi(api_client)
    facility_id = 'facility_id_example' # str | 
    start = 'start_example' # str |  (optional)
    end = 'end_example' # str |  (optional)
    page = 'page_example' # str |  (optional)
    limit = 'limit_example' # str |  (optional)

    try:
        # List carbon records
        api_response = api_instance.api_v1_carbon_records_facility_id_get(facility_id, start=start, end=end, page=page, limit=limit)
        print("The response of CarbonAttestationApi->api_v1_carbon_records_facility_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CarbonAttestationApi->api_v1_carbon_records_facility_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **facility_id** | **str**|  | 
 **start** | **str**|  | [optional] 
 **end** | **str**|  | [optional] 
 **page** | **str**|  | [optional] 
 **limit** | **str**|  | [optional] 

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

# **api_v1_carbon_summary_facility_id_get**
> ApiAuthLoginPost200Response api_v1_carbon_summary_facility_id_get(facility_id)

Carbon summary

Aggregated carbon summary for a facility.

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
    api_instance = energyatit.CarbonAttestationApi(api_client)
    facility_id = 'facility_id_example' # str | 

    try:
        # Carbon summary
        api_response = api_instance.api_v1_carbon_summary_facility_id_get(facility_id)
        print("The response of CarbonAttestationApi->api_v1_carbon_summary_facility_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CarbonAttestationApi->api_v1_carbon_summary_facility_id_get: %s\n" % e)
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

# **api_v1_carbon_verify_meter_id_get**
> ApiAuthLoginPost200Response api_v1_carbon_verify_meter_id_get(meter_id)

Verify hash chain

Verify the SHA-256 hash chain integrity for a meter.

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
    api_instance = energyatit.CarbonAttestationApi(api_client)
    meter_id = 'meter_id_example' # str | 

    try:
        # Verify hash chain
        api_response = api_instance.api_v1_carbon_verify_meter_id_get(meter_id)
        print("The response of CarbonAttestationApi->api_v1_carbon_verify_meter_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CarbonAttestationApi->api_v1_carbon_verify_meter_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **meter_id** | **str**|  | 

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

