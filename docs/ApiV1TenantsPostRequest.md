# ApiV1TenantsPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**slug** | **str** |  | 
**tier** | **str** |  | [optional] 

## Example

```python
from energyatit.models.api_v1_tenants_post_request import ApiV1TenantsPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1TenantsPostRequest from a JSON string
api_v1_tenants_post_request_instance = ApiV1TenantsPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1TenantsPostRequest.to_json())

# convert the object into a dict
api_v1_tenants_post_request_dict = api_v1_tenants_post_request_instance.to_dict()
# create an instance of ApiV1TenantsPostRequest from a dict
api_v1_tenants_post_request_from_dict = ApiV1TenantsPostRequest.from_dict(api_v1_tenants_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


