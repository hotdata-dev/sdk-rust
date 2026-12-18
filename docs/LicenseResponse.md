# LicenseResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires** | Option<**String**> | The last day the license is valid (UTC). It is valid through the end of this day. | [optional]
**grace_days** | Option<**i32**> | How many days after `expires` the instance keeps serving. | [optional]
**install_id** | Option<**String**> | The ID of this installation, the same across restarts and for every instance that shares its catalog. | [optional]
**issued** | Option<**String**> | The date the license was issued (UTC). | [optional]
**kind** | Option<[**models::LicenseKind**](LicenseKind.md)> |  | [optional]
**license_id** | Option<**String**> | The license's ID. | [optional]
**licensed** | **bool** | Whether this instance runs under a license. Self-hosted installs do; instances that Hotdata hosts do not. | 
**org_id** | Option<**String**> | The ID of the organization the license was issued to. | [optional]
**plan** | Option<**String**> | The plan the license is for. | [optional]
**state** | Option<[**models::LicenseState**](LicenseState.md)> |  | [optional]
**warn_days** | Option<**i32**> | How many days before `expires` the license starts to warn that it is expiring. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


