# ApiV1TenantsIdPatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**slug** | **str** |  | [optional] 
**tier** | **str** |  | [optional] 

## Example

```python
from energyatit.models.api_v1_tenants_id_patch_request import ApiV1TenantsIdPatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1TenantsIdPatchRequest from a JSON string
api_v1_tenants_id_patch_request_instance = ApiV1TenantsIdPatchRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1TenantsIdPatchRequest.to_json())

# convert the object into a dict
api_v1_tenants_id_patch_request_dict = api_v1_tenants_id_patch_request_instance.to_dict()
# create an instance of ApiV1TenantsIdPatchRequest from a dict
api_v1_tenants_id_patch_request_from_dict = ApiV1TenantsIdPatchRequest.from_dict(api_v1_tenants_id_patch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


