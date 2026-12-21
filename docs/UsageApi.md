# \UsageApi

All URIs are relative to *https://api.hotdata.dev*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_usage**](UsageApi.md#get_usage) | **GET** /v1/usage | Get workspace usage snapshot



## get_usage

> models::WorkspaceUsageResponse get_usage(since, until, include_storage)
Get workspace usage snapshot

Get bytes scanned, query count and stream bytes ingested from `since` up to `until`, plus current storage size. Set `since` and `until` to the start and end of your billing period so the totals match your invoice.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**since** | Option<**String**> | Start of the period, as an ISO 8601 timestamp. Default: the start of the current calendar month, in UTC. |  |
**until** | Option<**String**> | End of the period, as an ISO 8601 timestamp, exclusive. Default: no end. Stream bytes are counted by the minute, so `since` and `until` are each truncated to the start of their minute for them. |  |
**include_storage** | Option<**bool**> | Whether to measure the current storage footprint. Default: true. With false, the response has the period totals only, without `storage_bytes` and `storage_captured_at`, and the request skips the storage measurement, which on a large workspace lists many objects. |  |

### Return type

[**models::WorkspaceUsageResponse**](WorkspaceUsageResponse.md)

### Authorization

[WorkspaceId](../README.md#WorkspaceId), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

