# energyatit.AuthenticationApi

All URIs are relative to *https://energyatit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_auth_login_post**](AuthenticationApi.md#api_auth_login_post) | **POST** /api/auth/login | Login
[**api_auth_me_get**](AuthenticationApi.md#api_auth_me_get) | **GET** /api/auth/me | Current user profile
[**api_auth_refresh_post**](AuthenticationApi.md#api_auth_refresh_post) | **POST** /api/auth/refresh | Refresh token
[**api_auth_register_post**](AuthenticationApi.md#api_auth_register_post) | **POST** /api/auth/register | Register a new user


# **api_auth_login_post**
> ApiAuthLoginPost200Response api_auth_login_post(api_auth_login_post_request)

Login

Authenticate with email/password. Returns JWT with userId, tenantId, role.

### Example


```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_auth_login_post_request import ApiAuthLoginPostRequest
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
    api_instance = energyatit.AuthenticationApi(api_client)
    api_auth_login_post_request = energyatit.ApiAuthLoginPostRequest() # ApiAuthLoginPostRequest | 

    try:
        # Login
        api_response = api_instance.api_auth_login_post(api_auth_login_post_request)
        print("The response of AuthenticationApi->api_auth_login_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->api_auth_login_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_auth_login_post_request** | [**ApiAuthLoginPostRequest**](ApiAuthLoginPostRequest.md)|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

No authorization required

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

# **api_auth_me_get**
> ApiAuthLoginPost200Response api_auth_me_get()

Current user profile

Returns user info including tenant memberships.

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
    api_instance = energyatit.AuthenticationApi(api_client)

    try:
        # Current user profile
        api_response = api_instance.api_auth_me_get()
        print("The response of AuthenticationApi->api_auth_me_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->api_auth_me_get: %s\n" % e)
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

# **api_auth_refresh_post**
> ApiAuthLoginPost200Response api_auth_refresh_post(api_auth_refresh_post_request)

Refresh token

Exchange refresh token for new access + refresh token pair.

### Example


```python
import energyatit
from energyatit.models.api_auth_login_post200_response import ApiAuthLoginPost200Response
from energyatit.models.api_auth_refresh_post_request import ApiAuthRefreshPostRequest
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
    api_instance = energyatit.AuthenticationApi(api_client)
    api_auth_refresh_post_request = energyatit.ApiAuthRefreshPostRequest() # ApiAuthRefreshPostRequest | 

    try:
        # Refresh token
        api_response = api_instance.api_auth_refresh_post(api_auth_refresh_post_request)
        print("The response of AuthenticationApi->api_auth_refresh_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->api_auth_refresh_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_auth_refresh_post_request** | [**ApiAuthRefreshPostRequest**](ApiAuthRefreshPostRequest.md)|  | 

### Return type

[**ApiAuthLoginPost200Response**](ApiAuthLoginPost200Response.md)

### Authorization

No authorization required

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

# **api_auth_register_post**
> ApiAuthRegisterPost201Response api_auth_register_post(api_auth_register_post_request)

Register a new user

Creates user + default tenant membership. Returns JWT.

### Example


```python
import energyatit
from energyatit.models.api_auth_register_post201_response import ApiAuthRegisterPost201Response
from energyatit.models.api_auth_register_post_request import ApiAuthRegisterPostRequest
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
    api_instance = energyatit.AuthenticationApi(api_client)
    api_auth_register_post_request = energyatit.ApiAuthRegisterPostRequest() # ApiAuthRegisterPostRequest | 

    try:
        # Register a new user
        api_response = api_instance.api_auth_register_post(api_auth_register_post_request)
        print("The response of AuthenticationApi->api_auth_register_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->api_auth_register_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_auth_register_post_request** | [**ApiAuthRegisterPostRequest**](ApiAuthRegisterPostRequest.md)|  | 

### Return type

[**ApiAuthRegisterPost201Response**](ApiAuthRegisterPost201Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | User created |  -  |
**400** | Validation error |  -  |
**409** | Email in use |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

