# ApiV1DrEventsPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signal_type** | **str** |  | 
**signal_source** | **str** |  | [optional] 
**facility_id** | **str** |  | 
**target_reduction_kw** | **float** |  | [optional] 
**scheduled_start** | **datetime** |  | 
**scheduled_end** | **datetime** |  | [optional] 
**duration_minutes** | **int** |  | [optional] 

## Example

```python
from energyatit.models.api_v1_dr_events_post_request import ApiV1DrEventsPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1DrEventsPostRequest from a JSON string
api_v1_dr_events_post_request_instance = ApiV1DrEventsPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1DrEventsPostRequest.to_json())

# convert the object into a dict
api_v1_dr_events_post_request_dict = api_v1_dr_events_post_request_instance.to_dict()
# create an instance of ApiV1DrEventsPostRequest from a dict
api_v1_dr_events_post_request_from_dict = ApiV1DrEventsPostRequest.from_dict(api_v1_dr_events_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


