# # HostingV1BackupsRestoreFilesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archiveId** | **string** | &#x60;archive_id&#x60; of a &#x60;files&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; |
**snapshotId** | **string** | &#x60;snapshot_id&#x60; of the same &#x60;files&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; |
**paths** | **string[]** | Files and directories to restore. Each path starts with the account username followed by &#x60;/&#x60;, directories end with &#x60;/&#x60;, and no path contains &#x60;..&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
