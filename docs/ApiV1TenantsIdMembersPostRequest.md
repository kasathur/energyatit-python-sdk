# ApiV1TenantsIdMembersPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **int** |  | 
**role** | **str** |  | [optional] 

## Example

```python
from energyatit.models.api_v1_tenants_id_members_post_request import ApiV1TenantsIdMembersPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1TenantsIdMembersPostRequest from a JSON string
api_v1_tenants_id_members_post_request_instance = ApiV1TenantsIdMembersPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1TenantsIdMembersPostRequest.to_json())

# convert the object into a dict
api_v1_tenants_id_members_post_request_dict = api_v1_tenants_id_members_post_request_instance.to_dict()
# create an instance of ApiV1TenantsIdMembersPostRequest from a dict
api_v1_tenants_id_members_post_request_from_dict = ApiV1TenantsIdMembersPostRequest.from_dict(api_v1_tenants_id_members_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


