# \LicenseApi

All URIs are relative to *https://api.hotdata.dev*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_license**](LicenseApi.md#get_license) | **GET** /v1/license | Get license



## get_license

> models::LicenseResponse get_license()
Get license

Get the license this instance runs under: its ID, plan, dates and where it stands today, with the ID of this installation. Self-hosted installs run under a license. An instance that Hotdata hosts returns only `licensed: false`.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::LicenseResponse**](LicenseResponse.md)

### Authorization

[WorkspaceId](../README.md#WorkspaceId), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

