# DownloadArchive

A temporary ZIP archive built from selected files for download, which expires after a configured time. For example, used to download multiple files from Media Library

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**uncompressed_size** | **int** |  | [readonly] 
**size** | **int** |  | [readonly] 
**expires** | **str** |  | [readonly] 
**files** | [**[ZipInfo]**](ZipInfo.md) |  | [readonly] 
**name** | **str** |  | 
**path** | **str** |  | [readonly] 
**created_at** | **datetime** |  | [readonly] 
**task_info** | **bool, date, datetime, dict, float, int, list, str, none_type** |  | [optional] [readonly] 
**user** | **int, none_type** |  | [optional] [readonly] 

[[Back to Model list]](../#documentation-for-models) [[Back to API list]](../#documentation-for-api-endpoints) [[Back to README]](../)


