# # HostingV1BackupsBackupRequestResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Backup request ID (UUID), as returned when the backup was requested |
**type** | **string** | &#x60;create&#x60; for a backup of the account, such as one requested through this API; &#x60;download_prepare&#x60; for a backup being prepared for download in hPanel. |
**status** | **string** | &#x60;pending&#x60; while the operation runs, then &#x60;completed&#x60; or &#x60;failed&#x60; |
**createdAt** | **\DateTime** | When the backup operation was requested |
**updatedAt** | **\DateTime** | When the status last changed |
**error** | **string** | Why the operation failed, &#x60;null&#x60; unless the status is &#x60;failed&#x60; |
**archiveId** | **string** | ID of the created backup, &#x60;null&#x60; until a &#x60;create&#x60; request is &#x60;completed&#x60; |
**snapshotId** | **string** | ID of the backup part being prepared for download, &#x60;null&#x60; unless the type is &#x60;download_prepare&#x60; |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
