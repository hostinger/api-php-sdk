# # AIRouterV1UsageUsageStatsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **\DateTime** | Start of the period |
**until** | **\DateTime** | End of the period, when the stats were generated |
**totals** | [**\Hostinger\Model\AIRouterV1UsageUsageMetricsResource**](AIRouterV1UsageUsageMetricsResource.md) |  |
**stats** | [**\Hostinger\Model\AIRouterV1UsageUsageStatsBucketResource[]**](AIRouterV1UsageUsageStatsBucketResource.md) | Buckets sized by &#x60;period&#x60;, oldest first. Buckets without traffic are omitted |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
