# energyatit.TenantsApi

All URIs are relative to *https://energyatit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_v1_tenants_get**](TenantsApi.md#api_v1_tenants_get) | **GET** /api/v1/tenants | List my tenants
[**api_v1_tenants_id_get**](TenantsApi.md#api_v1_tenants_id_get) | **GET** /api/v1/tenants/{id} | Get tenant
[**api_v1_tenants_id_members_get**](TenantsApi.md#api_v1_tenants_id_members_get) | **GET** /api/v1/tenants/{id}/members | List members
[**api_v1_tenants_id_members_post**](TenantsApi.md#api_v1_tenants_id_members_post) | **POST** /api/v1/tenants/{id}/members | Add member
[**api_v1_tenants_id_members_user_id_delete**](TenantsApi.md#api_v1_tenants_id_members_user_id_delete) | **DELETE** /api/v1/tenants/{id}/members/{userId} | Remove member
[**api_v1_tenants_id_patch**](TenantsApi.md#api_v1_tenants_id_patch) | **PATCH** /api/v1/tenants/{id} | Update tenant
[**api_v1_tenants_post**](TenantsApi.md#api_v1_tenants_post) | **POST** /api/v1/tenants | Create tenant


# **api_v1_tenants_get**
> ApiAuthLoginPost200Response api_v1_tenants_get()

List my tenants

List tenants the current user belongs to.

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
    api_instance = energyatit.TenantsApi(api_client)

    try:
        # List my tenants
        api_response = api_instance.api_v1_tenants_get()
        print("The response of TenantsApi->api_v1_tenants_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantsApi->api_v1_tenants_get: %s\n" % e)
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

# **api_v1_tenants_id_get**
> ApiAuthLoginPost200Response api_v1_tenants_id_get(id)

Get tenant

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
    api_instance = energyatit.TenantsApi(api_client)
    id = 'id_example' # str | Tenant UUID

    try:
        # Get tenant
        api_response = api_instance.api_v1_tenants_id_get(id)
        print("The response of TenantsApi->api_v1_tenants_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantsApi->api_v1_tenants_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Tenant UUID | 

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

# **api_v1_tenants_id_members_get**
> ApiAuthLoginPost200Response api_v1_tenants_id_members_get(id)

List members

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
    api_instance = energyatit.TenantsApi(api_client)
    id = 'id_example' # str | 

    try:
        # List members
        api_response = api_instance.api_v1_tenants_id_members_get(id)
        print("The response of TenantsApi->api_v1_tenants_id_members_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantsApi->api_v1_tenants_id_members_get: %s\n" % e)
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

# **api_v1_tenants_id_members_post**
> ApiAuthLoginPost200Response api_v1_tenants_id_members_post(id, api_v1_tenants_id_members_post_request)

Add member

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_v1_tenants_id_members_post_request import ApiV1TenantsIdMembersPostRequest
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
    api_instance = energyatit.TenantsApi(api_client)
    id = 'id_example' # str | 
    api_v1_tenants_id_members_post_request = energyatit.ApiV1TenantsIdMembersPostRequest() # ApiV1TenantsIdMembersPostRequest | 

    try:
        # Add member
        api_response = api_instance.api_v1_tenants_id_members_post(id, api_v1_tenants_id_members_post_request)
        print("The response of TenantsApi->api_v1_tenants_id_members_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantsApi->api_v1_tenants_id_members_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **api_v1_tenants_id_members_post_request** | [**ApiV1TenantsIdMembersPostRequest**](ApiV1TenantsIdMembersPostRequest.md)|  | 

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

# **api_v1_tenants_id_members_user_id_delete**
> ApiAuthLoginPost200Response api_v1_tenants_id_members_user_id_delete(id, user_id)

Remove member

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
    api_instance = energyatit.TenantsApi(api_client)
    id = 'id_example' # str | 
    user_id = 'user_id_example' # str | 

    try:
        # Remove member
        api_response = api_instance.api_v1_tenants_id_members_user_id_delete(id, user_id)
        print("The response of TenantsApi->api_v1_tenants_id_members_user_id_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantsApi->api_v1_tenants_id_members_user_id_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **user_id** | **str**|  | 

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

# **api_v1_tenants_id_patch**
> ApiAuthLoginPost200Response api_v1_tenants_id_patch(id, api_v1_tenants_id_patch_request)

Update tenant

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_v1_tenants_id_patch_request import ApiV1TenantsIdPatchRequest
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
    api_instance = energyatit.TenantsApi(api_client)
    id = 'id_example' # str | 
    api_v1_tenants_id_patch_request = energyatit.ApiV1TenantsIdPatchRequest() # ApiV1TenantsIdPatchRequest | 

    try:
        # Update tenant
        api_response = api_instance.api_v1_tenants_id_patch(id, api_v1_tenants_id_patch_request)
        print("The response of TenantsApi->api_v1_tenants_id_patch:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantsApi->api_v1_tenants_id_patch: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **api_v1_tenants_id_patch_request** | [**ApiV1TenantsIdPatchRequest**](ApiV1TenantsIdPatchRequest.md)|  | 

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

# **api_v1_tenants_post**
> ApiAuthLoginPost200Response api_v1_tenants_post(api_v1_tenants_post_request)

Create tenant

Create a new tenant (Admin only). Creator auto-added as owner.

### Example

* Api Key Authentication (ApiKeyAuth):
* Bearer (JWT) Authentication (BearerAuth):

```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_v1_tenants_post_request import ApiV1TenantsPostRequest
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
    api_instance = energyatit.TenantsApi(api_client)
    api_v1_tenants_post_request = energyatit.ApiV1TenantsPostRequest() # ApiV1TenantsPostRequest | 

    try:
        # Create tenant
        api_response = api_instance.api_v1_tenants_post(api_v1_tenants_post_request)
        print("The response of TenantsApi->api_v1_tenants_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantsApi->api_v1_tenants_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_v1_tenants_post_request** | [**ApiV1TenantsPostRequest**](ApiV1TenantsPostRequest.md)|  | 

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

