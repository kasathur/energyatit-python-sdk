# ApiAuthRefreshPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**refresh_token** | **str** |  | 

## Example

```python
from energyatit.models.api_auth_refresh_post_request import ApiAuthRefreshPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiAuthRefreshPostRequest from a JSON string
api_auth_refresh_post_request_instance = ApiAuthRefreshPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiAuthRefreshPostRequest.to_json())

# convert the object into a dict
api_auth_refresh_post_request_dict = api_auth_refresh_post_request_instance.to_dict()
# create an instance of ApiAuthRefreshPostRequest from a dict
api_auth_refresh_post_request_from_dict = ApiAuthRefreshPostRequest.from_dict(api_auth_refresh_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


