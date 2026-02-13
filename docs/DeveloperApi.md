# energyatit.DeveloperApi

All URIs are relative to *https://energyatit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_developer_examples_language_get**](DeveloperApi.md#api_v1_developer_examples_language_get) | **GET** /api/v1/developer/examples/{language} | Code examples
[**api_v1_developer_openapi_json_get**](DeveloperApi.md#api_v1_developer_openapi_json_get) | **GET** /api/v1/developer/openapi.json | OpenAPI spec
[**api_v1_developer_quickstart_get**](DeveloperApi.md#api_v1_developer_quickstart_get) | **GET** /api/v1/developer/quickstart | Quickstart guide


# **api_v1_developer_examples_language_get**
> ApiAuthLoginPost200Response api_v1_developer_examples_language_get(language)

Code examples

Working code examples by language (python, node, curl).

### Example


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


# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.DeveloperApi(api_client)
    language = 'language_example' # str | python | node | curl

    try:
        # Code examples
        api_response = api_instance.api_v1_developer_examples_language_get(language)
        print("The response of DeveloperApi->api_v1_developer_examples_language_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeveloperApi->api_v1_developer_examples_language_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **language** | **str**| python | node | curl | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

No authorization required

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

# **api_v1_developer_openapi_json_get**
> ApiAuthLoginPost200Response api_v1_developer_openapi_json_get()

OpenAPI spec

Download raw OpenAPI 3.0 JSON spec for SDK generation.

### Example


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


# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.DeveloperApi(api_client)

    try:
        # OpenAPI spec
        api_response = api_instance.api_v1_developer_openapi_json_get()
        print("The response of DeveloperApi->api_v1_developer_openapi_json_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeveloperApi->api_v1_developer_openapi_json_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

No authorization required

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

# **api_v1_developer_quickstart_get**
> ApiAuthLoginPost200Response api_v1_developer_quickstart_get()

Quickstart guide

Step-by-step getting started guide with code examples.

### Example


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


# Enter a context with an instance of the API client
with energyatit.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = energyatit.DeveloperApi(api_client)

    try:
        # Quickstart guide
        api_response = api_instance.api_v1_developer_quickstart_get()
        print("The response of DeveloperApi->api_v1_developer_quickstart_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeveloperApi->api_v1_developer_quickstart_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

No authorization required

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

