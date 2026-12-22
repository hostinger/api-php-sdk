# Hostinger\GPUCatalogApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getLLMModelListV1()**](GPUCatalogApi.md#getLLMModelListV1) | **GET** /api/gpu/v1/llm-models | Get LLM model list |
| [**getLLMModelVariantListV1()**](GPUCatalogApi.md#getLLMModelVariantListV1) | **GET** /api/gpu/v1/llm-models/{llmModelId}/variants | Get LLM model variant list |
| [**getPoolInstanceTypesV1()**](GPUCatalogApi.md#getPoolInstanceTypesV1) | **GET** /api/gpu/v1/pools/{poolId}/instances | Get pool instance types |
| [**getPoolListV1()**](GPUCatalogApi.md#getPoolListV1) | **GET** /api/gpu/v1/pools | Get pool list |
| [**getPoolOSTemplatesV1()**](GPUCatalogApi.md#getPoolOSTemplatesV1) | **GET** /api/gpu/v1/pools/{poolId}/instances/{poolInstanceId}/os-templates | Get pool OS templates |


## `getLLMModelListV1()`

```php
getLLMModelListV1($locale): \Hostinger\Model\GPUV1LlmModelLlmModelResource[]
```

Get LLM model list

Retrieve the LLM models that can be run on a GPU instance, popular models first.  Each model carries the lowest hourly price among its variants, in credit cents (100 = 1 credit).  Use this endpoint to choose a model before listing its variants.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\GPUCatalogApi(config: $config);
$locale = en_US; // string | Language of the returned `description` fields, as language_COUNTRY. A description without a translation is returned in English.

try {
    $result = $apiInstance->getLLMModelListV1($locale);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GPUCatalogApi->getLLMModelListV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **locale** | **string**| Language of the returned &#x60;description&#x60; fields, as language_COUNTRY. A description without a translation is returned in English. | [optional] [default to &#39;en_US&#39;] |

### Return type

[**\Hostinger\Model\GPUV1LlmModelLlmModelResource[]**](../Model/GPUV1LlmModelLlmModelResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLLMModelVariantListV1()`

```php
getLLMModelVariantListV1($llmModelId, $locale): \Hostinger\Model\GPUV1LlmModelVariantResource[]
```

Get LLM model variant list

Retrieve the variants of a specified LLM model, ordered by parameter count.  Each variant lists the GPU groups it is sold on, cheapest first, with whether it can be booked there right now and the lowest hourly price in credit cents (100 = 1 credit).  Use this endpoint to pick a model size and the GPU to run it on.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\GPUCatalogApi(config: $config);
$llmModelId = 7; // int | LLM model ID
$locale = en_US; // string | Language of the returned `description` fields, as language_COUNTRY. A description without a translation is returned in English.

try {
    $result = $apiInstance->getLLMModelVariantListV1($llmModelId, $locale);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GPUCatalogApi->getLLMModelVariantListV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **llmModelId** | **int**| LLM model ID | |
| **locale** | **string**| Language of the returned &#x60;description&#x60; fields, as language_COUNTRY. A description without a translation is returned in English. | [optional] [default to &#39;en_US&#39;] |

### Return type

[**\Hostinger\Model\GPUV1LlmModelVariantResource[]**](../Model/GPUV1LlmModelVariantResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPoolInstanceTypesV1()`

```php
getPoolInstanceTypesV1($poolId): \Hostinger\Model\GPUV1PoolPoolInstanceResource[]
```

Get pool instance types

Retrieve the instance types offered by a specified GPU pool, ordered by CPU core count.  Each instance type describes its CPU, memory and storage, and its hourly price. Only instance types that can currently be ordered are returned.  Use this endpoint to choose the `pool_instance_id` for a new GPU instance.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\GPUCatalogApi(config: $config);
$poolId = 12; // int | GPU pool ID

try {
    $result = $apiInstance->getPoolInstanceTypesV1($poolId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GPUCatalogApi->getPoolInstanceTypesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **poolId** | **int**| GPU pool ID | |

### Return type

[**\Hostinger\Model\GPUV1PoolPoolInstanceResource[]**](../Model/GPUV1PoolPoolInstanceResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPoolListV1()`

```php
getPoolListV1(): \Hostinger\Model\GPUV1PoolPoolResource[]
```

Get pool list

Retrieve all available GPU pools, ordered by name.  A pool serves GPU accelerators of one model from a single region.  Use this endpoint to choose a pool before listing its instance types.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\GPUCatalogApi(config: $config);

try {
    $result = $apiInstance->getPoolListV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GPUCatalogApi->getPoolListV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\GPUV1PoolPoolResource[]**](../Model/GPUV1PoolPoolResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPoolOSTemplatesV1()`

```php
getPoolOSTemplatesV1($poolId, $poolInstanceId): \Hostinger\Model\GPUV1OsTemplateOsTemplateResource[]
```

Get pool OS templates

Retrieve the OS templates that can be installed on a specified GPU pool instance type.  Use this endpoint to choose the `os_template_id` for a new GPU instance.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\GPUCatalogApi(config: $config);
$poolId = 12; // int | GPU pool ID
$poolInstanceId = 232; // int | GPU pool instance type ID

try {
    $result = $apiInstance->getPoolOSTemplatesV1($poolId, $poolInstanceId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GPUCatalogApi->getPoolOSTemplatesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **poolId** | **int**| GPU pool ID | |
| **poolInstanceId** | **int**| GPU pool instance type ID | |

### Return type

[**\Hostinger\Model\GPUV1OsTemplateOsTemplateResource[]**](../Model/GPUV1OsTemplateOsTemplateResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
