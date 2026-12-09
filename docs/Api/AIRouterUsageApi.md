# Hostinger\AIRouterUsageApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAIRouterAPIKeyUsageV1()**](AIRouterUsageApi.md#getAIRouterAPIKeyUsageV1) | **GET** /api/ai-router/v1/usage/keys/{keyId} | Get AI Router API key usage |
| [**getAIRouterAccountUsageV1()**](AIRouterUsageApi.md#getAIRouterAccountUsageV1) | **GET** /api/ai-router/v1/usage | Get AI Router account usage |


## `getAIRouterAPIKeyUsageV1()`

```php
getAIRouterAPIKeyUsageV1($keyId, $period): \Hostinger\Model\AIRouterV1UsageUsageStatsResource
```

Get AI Router API key usage

Retrieve AI Router usage of a specified API key over a trailing period: requests, errors, token counts, average latency and credits charged (1 credit = $0.01). The response holds totals for the period and hourly or daily buckets, each broken down per model.  Use this endpoint to see what a single application or teammate spends through its key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterUsageApi(config: $config);
$keyId = 42; // int | AI Router API key ID
$period = 7d; // string | Trailing time range ending now: `1h` or `24h` (hourly buckets), `7d` or `30d` (daily buckets)

try {
    $result = $apiInstance->getAIRouterAPIKeyUsageV1($keyId, $period);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterUsageApi->getAIRouterAPIKeyUsageV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyId** | **int**| AI Router API key ID | |
| **period** | **string**| Trailing time range ending now: &#x60;1h&#x60; or &#x60;24h&#x60; (hourly buckets), &#x60;7d&#x60; or &#x60;30d&#x60; (daily buckets) | [optional] [default to &#39;24h&#39;] |

### Return type

[**\Hostinger\Model\AIRouterV1UsageUsageStatsResource**](../Model/AIRouterV1UsageUsageStatsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAIRouterAccountUsageV1()`

```php
getAIRouterAccountUsageV1($period): \Hostinger\Model\AIRouterV1UsageUsageStatsResource
```

Get AI Router account usage

Retrieve AI Router usage of your whole account over a trailing period: requests, errors, token counts, average latency and credits charged (1 credit = $0.01). The response holds totals for the period and hourly or daily buckets, each broken down per model.  Use this endpoint to track spending and traffic across all of your API keys.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterUsageApi(config: $config);
$period = 7d; // string | Trailing time range ending now: `1h` or `24h` (hourly buckets), `7d` or `30d` (daily buckets)

try {
    $result = $apiInstance->getAIRouterAccountUsageV1($period);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterUsageApi->getAIRouterAccountUsageV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **period** | **string**| Trailing time range ending now: &#x60;1h&#x60; or &#x60;24h&#x60; (hourly buckets), &#x60;7d&#x60; or &#x60;30d&#x60; (daily buckets) | [optional] [default to &#39;24h&#39;] |

### Return type

[**\Hostinger\Model\AIRouterV1UsageUsageStatsResource**](../Model/AIRouterV1UsageUsageStatsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
