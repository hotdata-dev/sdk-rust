# WorkspaceUsageResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bytes_scanned** | **i64** | Total `bytes_scanned` of succeeded and failed query runs since `since` (and before `until`). Reads served from cache are not counted. | 
**ingest_bytes** | **i64** | Uncompressed bytes of the rows that streams stored since `since` (and before `until`), counted by the minute they were stored in: `since` and `until` are each truncated to the start of their minute, so two periods where one's `until` is the other's `since` count each row once. It is the size of the values the rows hold, not of the request body. A value kept as JSON text, such as an object under a key the stream has no column for, counts as it was written. Rows a stream refused are not counted. | 
**query_count** | **i64** | Number of succeeded and failed query runs since `since` (and before `until`). | 
**since** | **String** | Start of the period these totals cover. | 
**storage_bytes** | Option<**i64**> | Bytes the workspace stores now: table data, uploads not yet loaded, and caches and indexes. Absent when the request set `include_storage=false`. | [optional]
**storage_captured_at** | Option<**String**> | When `storage_bytes` was measured. Absent when the request set `include_storage=false`. | [optional]
**until** | Option<**String**> | End of the period these totals cover (exclusive), when one was given. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


