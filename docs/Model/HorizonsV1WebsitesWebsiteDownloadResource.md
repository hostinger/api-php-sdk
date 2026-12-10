# # HorizonsV1WebsitesWebsiteDownloadResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **string** | &#x60;live&#x60; for the published website, &#x60;test&#x60; for the preview |
**status** | **string** | &#x60;preparing&#x60; while the archive is being made, then &#x60;ready&#x60; with a &#x60;url&#x60;, or &#x60;failed&#x60; with an &#x60;error_code&#x60; |
**step** | **string** | While &#x60;preparing&#x60;: &#x60;backing_up&#x60; the website, then &#x60;preparing_archive&#x60;. Null otherwise. |
**startedAt** | **\DateTime** | When the download was started |
**url** | **string** | Link to the &#x60;.tar.gz&#x60; archive of the project, set once &#x60;ready&#x60;. It needs no login: anyone who has it can download the website&#39;s code, its &#x60;.env&#x60; secrets and its database data until &#x60;expires_at&#x60;. |
**sizeBytes** | **int** | Size of the archive in bytes, set once &#x60;ready&#x60; |
**expiresAt** | **\DateTime** | When the &#x60;url&#x60; stops working, set once &#x60;ready&#x60; |
**errorCode** | **string** | Why the download &#x60;failed&#x60;, or null. &#x60;backup_busy&#x60;: the website was busy being backed up, and starting the download again in a few minutes may work. &#x60;project_download_failed&#x60;: anything else. |
**backupId** | **string** | The daily backup being downloaded, or null when the download took its own backup |
**backupCreatedAt** | **\DateTime** | When the backup being downloaded was taken, or null |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
