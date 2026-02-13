# ApiV1CarbonRecordPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meter_id** | **str** |  | 
**facility_id** | **str** |  | 
**timestamp** | **datetime** |  | 
**kwh** | **float** |  | 
**grid_zone** | **str** |  | [optional] 

## Example

```python
from energyatit.models.api_v1_carbon_record_post_request import ApiV1CarbonRecordPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1CarbonRecordPostRequest from a JSON string
api_v1_carbon_record_post_request_instance = ApiV1CarbonRecordPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1CarbonRecordPostRequest.to_json())

# convert the object into a dict
api_v1_carbon_record_post_request_dict = api_v1_carbon_record_post_request_instance.to_dict()
# create an instance of ApiV1CarbonRecordPostRequest from a dict
api_v1_carbon_record_post_request_from_dict = ApiV1CarbonRecordPostRequest.from_dict(api_v1_carbon_record_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


