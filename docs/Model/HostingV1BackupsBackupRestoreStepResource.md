# # HostingV1BackupsBackupRestoreStepResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the restore step |
**snapshotName** | **string** | Name of the restored backup part |
**domain** | **string** | Domain of the restored website, &#x60;null&#x60; when the step has none |
**paths** | **string[]** | Restored files and directories, each the account username followed by the path inside the home directory; &#x60;null&#x60; when the step restored no files or the paths were not recorded |
**databaseName** | **string** | Restored database, &#x60;null&#x60; when the step has no database |
**type** | **string** | What the step restores |
**status** | **string** | &#x60;processing&#x60; while the step runs, then &#x60;completed&#x60; or &#x60;failed&#x60; |
**error** | **string** | Why the step failed, &#x60;null&#x60; when it did not fail or no reason was recorded |
**errorCode** | **string** | Machine-readable reason of &#x60;error&#x60;, &#x60;null&#x60; when &#x60;error&#x60; is &#x60;null&#x60; |
**createdAt** | **\DateTime** | When the step was started |
**completedAt** | **\DateTime** | When the step finished, &#x60;null&#x60; while it is processing |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
