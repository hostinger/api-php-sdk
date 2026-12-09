# Hostinger\AIRouterModelsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAIRouterModelsV1()**](AIRouterModelsApi.md#getAIRouterModelsV1) | **GET** /api/ai-router/v1/models | Get AI Router models |


## `getAIRouterModelsV1()`

```php
getAIRouterModelsV1(): \Hostinger\Model\AIRouterV1ModelModelResource[]
```

Get AI Router models

Retrieve the models available through the AI Router, with their context size, token limits, supported endpoints and parameters, and per-token prices in credits (1 credit = $0.01).  Use this endpoint to pick a model code to call, or to list in an API key's `blocked_models`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterModelsApi(config: $config);

try {
    $result = $apiInstance->getAIRouterModelsV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterModelsApi->getAIRouterModelsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\AIRouterV1ModelModelResource[]**](../Model/AIRouterV1ModelModelResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
