# Comment

A text comment (potentially with tags, timecode and visual markup) left by a user for an asset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**assignee** | **bool, date, datetime, dict, float, int, list, str, none_type** |  | 
**drawing** | **{str: (bool, date, datetime, dict, float, int, list, str, none_type)}, none_type** |  | 
**tags** | [**[Tag]**](Tag.md) |  | 
**sync_id** | **str** |  | [readonly] 
**date** | **datetime** |  | [readonly] 
**text** | **str** |  | 
**time** | **float, none_type** | Timecode position in the media, in seconds, that the comment refers to. | 
**is_cloud** | **bool** |  | 
**resolved** | **bool** |  | [readonly] 
**asset** | **int** |  | 
**root** | **int, none_type** |  | 
**parent** | **int, none_type** |  | 
**user** | **bool, date, datetime, dict, float, int, list, str, none_type** |  | [optional] [readonly] 
**full_asset** | [**Asset**](Asset.md) |  | [optional] 
**resolved_date** | **datetime, none_type** |  | [optional] [readonly] 

[[Back to Model list]](../#documentation-for-models) [[Back to API list]](../#documentation-for-api-endpoints) [[Back to README]](../)


