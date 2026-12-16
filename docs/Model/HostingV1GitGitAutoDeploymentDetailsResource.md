# # HostingV1GitGitAutoDeploymentDetailsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | **string** | Repository owner login |
**repository** | **string** | Repository name |
**branch** | **string** | Deployed branch |
**installationUuid** | **string** | Git installation the repository was accessed through |
**commit** | [**\Hostinger\Model\HostingV1GitGitCommitResource**](HostingV1GitGitCommitResource.md) |  |
**directory** | **string** | Directory under the document root the repository was deployed into; empty for the document root itself |
**sourceDirectory** | **string** | Folder of the repository that was deployed; empty for the repository root |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
