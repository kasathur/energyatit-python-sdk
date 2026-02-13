# ApiAuthRegisterPost400Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from energyatit.models.api_auth_register_post400_response import ApiAuthRegisterPost400Response

# TODO update the JSON string below
json = "{}"
# create an instance of ApiAuthRegisterPost400Response from a JSON string
api_auth_register_post400_response_instance = ApiAuthRegisterPost400Response.from_json(json)
# print the JSON string representation of the object
print(ApiAuthRegisterPost400Response.to_json())

# convert the object into a dict
api_auth_register_post400_response_dict = api_auth_register_post400_response_instance.to_dict()
# create an instance of ApiAuthRegisterPost400Response from a dict
api_auth_register_post400_response_from_dict = ApiAuthRegisterPost400Response.from_dict(api_auth_register_post400_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


