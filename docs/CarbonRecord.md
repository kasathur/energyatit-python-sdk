# CarbonRecord


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**meter_id** | **str** |  | [optional] 
**facility_id** | **str** |  | [optional] 
**timestamp** | **datetime** |  | [optional] 
**kwh** | **float** |  | [optional] 
**carbon_kg** | **float** |  | [optional] 
**hash_current** | **str** |  | [optional] 
**attestation_status** | **str** |  | [optional] 

## Example

```python
from energyatit.models.carbon_record import CarbonRecord

# TODO update the JSON string below
json = "{}"
# create an instance of CarbonRecord from a JSON string
carbon_record_instance = CarbonRecord.from_json(json)
# print the JSON string representation of the object
print(CarbonRecord.to_json())

# convert the object into a dict
carbon_record_dict = carbon_record_instance.to_dict()
# create an instance of CarbonRecord from a dict
carbon_record_from_dict = CarbonRecord.from_dict(carbon_record_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


