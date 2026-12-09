# # ManagedAppsV1ApplicationContainerResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **string** | Docker Compose service the container runs |
**state** | **string** | Docker container state, such as &#x60;running&#x60;, &#x60;restarting&#x60;, &#x60;exited&#x60; or &#x60;created&#x60; |
**health** | **string** | Docker health check result, such as &#x60;starting&#x60;, &#x60;healthy&#x60; or &#x60;unhealthy&#x60;; null when the service has no health check |
**isMain** | **bool** | Whether this is the app&#39;s main service, the one that decides whether the app is ready |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
