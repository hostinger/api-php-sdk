# # HostingV1BackupsBackupRestoreResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the restore |
**snapshotName** | **string** | Name of the restored backup part, &#x60;null&#x60; for website and WordPress restores |
**domain** | **string** | Domain of the restored website, followed by its subdirectory when it has one; &#x60;null&#x60; for other restores |
**paths** | **string[]** | Restored files and directories, each the account username followed by the path inside the home directory; the username alone means the whole home directory. Website and WordPress restores list the paths of their files step. &#x60;null&#x60; when the whole files backup was restored, the restore has no files, or the paths were not recorded |
**databaseName** | **string** | Restored database; website and WordPress restores show the database of their database step. &#x60;null&#x60; when the restore has no database |
**type** | **string** | What was restored |
**status** | **string** | &#x60;processing&#x60; while the restore runs, then &#x60;completed&#x60; or &#x60;failed&#x60; |
**error** | **string** | Why the restore failed, &#x60;null&#x60; when it did not fail or no reason was recorded |
**errorCode** | **string** | Machine-readable reason of &#x60;error&#x60;, such as &#x60;disk_quota_exceeded&#x60;, &#x60;null&#x60; when &#x60;error&#x60; is &#x60;null&#x60;. A restore with steps reports the failure of the step that failed; &#x60;unknown&#x60; when the failure is not recognised. New codes can be added, so handle unlisted values |
**createdAt** | **\DateTime** | When the restore was started |
**completedAt** | **\DateTime** | When the restore finished, &#x60;null&#x60; while it is processing |
**children** | [**\Hostinger\Model\HostingV1BackupsBackupRestoreStepResource[]**](HostingV1BackupsBackupRestoreStepResource.md) | Array of [&#x60;Hosting.V1.Backups.BackupRestoreStepResource&#x60;](#model/hostingv1backupsbackuprestorestepresource) |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
