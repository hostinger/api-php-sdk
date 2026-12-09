# # HostingV1GitGitAutoDeploymentResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | Auto-deployment UUID, used to read its logs |
**state** | **string** | &#x60;deploying&#x60; while the deployment runs, then &#x60;completed&#x60; or &#x60;failed&#x60; |
**details** | [**\Hostinger\Model\HostingV1GitGitAutoDeploymentDetailsResource**](HostingV1GitGitAutoDeploymentDetailsResource.md) |  |
**errorMessage** | **string** | Why the deployment failed; null unless &#x60;state&#x60; is &#x60;failed&#x60; |
**createdAt** | **\DateTime** | When the deployment started |
**updatedAt** | **\DateTime** | When the deployment state last changed |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
