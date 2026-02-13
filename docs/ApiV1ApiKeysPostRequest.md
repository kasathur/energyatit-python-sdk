# ApiV1ApiKeysPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**permissions** | **List[str]** |  | [optional] 
**expires_in_days** | **int** |  | [optional] 

## Example

```python
from energyatit.models.api_v1_api_keys_post_request import ApiV1ApiKeysPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1ApiKeysPostRequest from a JSON string
api_v1_api_keys_post_request_instance = ApiV1ApiKeysPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1ApiKeysPostRequest.to_json())

# convert the object into a dict
api_v1_api_keys_post_request_dict = api_v1_api_keys_post_request_instance.to_dict()
# create an instance of ApiV1ApiKeysPostRequest from a dict
api_v1_api_keys_post_request_from_dict = ApiV1ApiKeysPostRequest.from_dict(api_v1_api_keys_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


