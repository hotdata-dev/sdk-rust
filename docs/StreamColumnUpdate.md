# StreamColumnUpdate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**indexed** | **bool** | `true` adds a text index to a `large_text` column. Rows stored from then on are indexed at once, and the rows stored before are indexed in the background: the column shows `backfilling` until they are. `false` is accepted only on a column without a text index, and changes nothing. | 
**name** | **String** | Column name. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


