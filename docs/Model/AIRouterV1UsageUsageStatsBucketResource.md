# # AIRouterV1UsageUsageStatsBucketResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** | Bucket start in UTC, formatted &#x60;Y-m-d H:i:s&#x60;. Daily buckets start at 00:00:00 |
**requests** | **int** |  |
**errors** | **int** |  |
**inputTokens** | **int** |  |
**outputTokens** | **int** |  |
**cacheReadTokens** | **int** |  |
**cacheWriteTokens** | **int** |  |
**chargedCost** | **string** | Credits charged (1 credit &#x3D; $0.01), 8 decimal places |
**cacheOptimization** | **string** | Credits saved by prompt caching (1 credit &#x3D; $0.01), 8 decimal places, informational only |
**avgLatencyMs** | **int** | Mean request latency in milliseconds, &#x60;0&#x60; when there were no requests |
**models** | [**\Hostinger\Model\AIRouterV1UsageUsageStatsModelResource[]**](AIRouterV1UsageUsageStatsModelResource.md) | Usage in this bucket per model, ordered by model code |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
