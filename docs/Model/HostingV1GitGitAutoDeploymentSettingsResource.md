# # HostingV1GitGitAutoDeploymentSettingsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**installationUuid** | **string** | Git installation the repository is accessed through |
**isEnabled** | **bool** | Whether pushes to the branch deploy automatically |
**owner** | **string** | Repository owner login |
**repository** | **string** | Repository name |
**branch** | **string** | Branch that is deployed |
**directory** | **string** | Subdirectory under the website document root the repository deploys into. Empty means the document root. |
**sourceDirectory** | **string** | Folder of the repository that is deployed. Empty means the repository root. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
