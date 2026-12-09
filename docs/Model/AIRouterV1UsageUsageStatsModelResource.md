# # AIRouterV1UsageUsageStatsModelResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **string** | Model code |
**name** | **string** | Model name from the catalog, &#x60;null&#x60; when the model is no longer in it |
**requests** | **int** |  |
**errors** | **int** |  |
**inputTokens** | **int** |  |
**outputTokens** | **int** |  |
**cacheReadTokens** | **int** |  |
**cacheWriteTokens** | **int** |  |
**chargedCost** | **string** | Credits charged (1 credit &#x3D; $0.01), 8 decimal places |
**cacheOptimization** | **string** | Credits saved by prompt caching (1 credit &#x3D; $0.01), 8 decimal places, informational only |
**avgLatencyMs** | **int** | Mean request latency in milliseconds, &#x60;0&#x60; when there were no requests |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
