# Hostinger\AIRouterBudgetApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAIRouterAccountBudgetV1()**](AIRouterBudgetApi.md#getAIRouterAccountBudgetV1) | **GET** /api/ai-router/v1/budget | Get AI Router account budget |
| [**setAIRouterAccountBudgetV1()**](AIRouterBudgetApi.md#setAIRouterAccountBudgetV1) | **PUT** /api/ai-router/v1/budget | Set AI Router account budget |


## `getAIRouterAccountBudgetV1()`

```php
getAIRouterAccountBudgetV1(): \Hostinger\Model\AIRouterV1BudgetBudgetResource
```

Get AI Router account budget

Retrieve the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all API keys together, on top of each key's own caps.  Returns 404 until the account has created its first API key.  Use this endpoint to check how much the account can spend through the AI Router.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterBudgetApi(config: $config);

try {
    $result = $apiInstance->getAIRouterAccountBudgetV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterBudgetApi->getAIRouterAccountBudgetV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\AIRouterV1BudgetBudgetResource**](../Model/AIRouterV1BudgetBudgetResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAIRouterAccountBudgetV1()`

```php
setAIRouterAccountBudgetV1($aIRouterV1BudgetUpdateRequest): \Hostinger\Model\AIRouterV1BudgetBudgetResource
```

Set AI Router account budget

Set the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all API keys together, on top of each key's own caps.  Send both fields every time: this replaces both caps. Send `0` or `null` to make a cap unlimited. The daily cap must not exceed the monthly cap.  Returns 404 until the account has created its first API key.  Use this endpoint to cap what the whole account can spend through the AI Router.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterBudgetApi(config: $config);
$aIRouterV1BudgetUpdateRequest = new \Hostinger\Model\AIRouterV1BudgetUpdateRequest(); // \Hostinger\Model\AIRouterV1BudgetUpdateRequest

try {
    $result = $apiInstance->setAIRouterAccountBudgetV1($aIRouterV1BudgetUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterBudgetApi->setAIRouterAccountBudgetV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **aIRouterV1BudgetUpdateRequest** | [**\Hostinger\Model\AIRouterV1BudgetUpdateRequest**](../Model/AIRouterV1BudgetUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\AIRouterV1BudgetBudgetResource**](../Model/AIRouterV1BudgetBudgetResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
