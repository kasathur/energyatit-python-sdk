# DrEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**signal_type** | **str** |  | [optional] 
**facility_id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**scheduled_start** | **datetime** |  | [optional] 
**target_reduction_kw** | **float** |  | [optional] 

## Example

```python
from energyatit.models.dr_event import DrEvent

# TODO update the JSON string below
json = "{}"
# create an instance of DrEvent from a JSON string
dr_event_instance = DrEvent.from_json(json)
# print the JSON string representation of the object
print(DrEvent.to_json())

# convert the object into a dict
dr_event_dict = dr_event_instance.to_dict()
# create an instance of DrEvent from a dict
dr_event_from_dict = DrEvent.from_dict(dr_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


