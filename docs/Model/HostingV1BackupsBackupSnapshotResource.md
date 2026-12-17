# # HostingV1BackupsBackupSnapshotResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archiveId** | **string** | ID of the backup the snapshot belongs to; pass it with &#x60;snapshot_id&#x60; to restore from the snapshot |
**snapshotId** | **string** | ID of the snapshot within its backup; pass it with &#x60;archive_id&#x60; to restore from the snapshot |
**name** | **string** | Snapshot file name. For a &#x60;databases&#x60; snapshot it starts with the database name. |
**type** | **string** | What the snapshot holds: &#x60;files&#x60; (the files of the account) or &#x60;databases&#x60; (one database) |
**origin** | **string** | Whether the backup of the snapshot was made on schedule or requested manually |
**createdAt** | **\DateTime** | When the snapshot was taken |
**sizeBytes** | **int** | Size of the data the snapshot was taken from, in bytes; &#x60;null&#x60; when it is zero or not known |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
