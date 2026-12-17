# # HostingV1BackupsRestoreDatabaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archiveId** | **string** | &#x60;archive_id&#x60; of a &#x60;databases&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; |
**snapshotId** | **string** | &#x60;snapshot_id&#x60; of the same &#x60;databases&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; |
**databaseName** | **string** | Database stored in the snapshot: the snapshot &#x60;name&#x60; up to its first dot, e.g. &#x60;u123456789_wordpress&#x60; for &#x60;u123456789_wordpress.20261104194506.sql.gz&#x60; |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
