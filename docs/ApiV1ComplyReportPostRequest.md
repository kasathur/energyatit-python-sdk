# ApiV1ComplyReportPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**facility_id** | **str** |  | 
**period_start** | **str** |  | 
**period_end** | **str** |  | 
**methodology** | **str** |  | [optional] 
**granularity** | **str** |  | [optional] 

## Example

```python
from energyatit.models.api_v1_comply_report_post_request import ApiV1ComplyReportPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1ComplyReportPostRequest from a JSON string
api_v1_comply_report_post_request_instance = ApiV1ComplyReportPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1ComplyReportPostRequest.to_json())

# convert the object into a dict
api_v1_comply_report_post_request_dict = api_v1_comply_report_post_request_instance.to_dict()
# create an instance of ApiV1ComplyReportPostRequest from a dict
api_v1_comply_report_post_request_from_dict = ApiV1ComplyReportPostRequest.from_dict(api_v1_comply_report_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


