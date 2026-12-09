# Hostinger\AIRouterAPIKeysApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAIRouterAPIKeyV1()**](AIRouterAPIKeysApi.md#createAIRouterAPIKeyV1) | **POST** /api/ai-router/v1/keys | Create AI Router API key |
| [**deleteAIRouterAPIKeyV1()**](AIRouterAPIKeysApi.md#deleteAIRouterAPIKeyV1) | **DELETE** /api/ai-router/v1/keys/{keyId} | Delete AI Router API key |
| [**getAIRouterAPIKeysV1()**](AIRouterAPIKeysApi.md#getAIRouterAPIKeysV1) | **GET** /api/ai-router/v1/keys | Get AI Router API keys |
| [**revealAIRouterAPIKeyV1()**](AIRouterAPIKeysApi.md#revealAIRouterAPIKeyV1) | **GET** /api/ai-router/v1/keys/{keyId}/reveal | Reveal AI Router API key |
| [**rotateAIRouterAPIKeyV1()**](AIRouterAPIKeysApi.md#rotateAIRouterAPIKeyV1) | **POST** /api/ai-router/v1/keys/{keyId}/rotate | Rotate AI Router API key |
| [**setAIRouterAPIKeyLimitsV1()**](AIRouterAPIKeysApi.md#setAIRouterAPIKeyLimitsV1) | **PATCH** /api/ai-router/v1/keys/{keyId} | Set AI Router API key limits |


## `createAIRouterAPIKeyV1()`

```php
createAIRouterAPIKeyV1($aIRouterV1KeyStoreRequest): \Hostinger\Model\AIRouterV1KeyKeySecretResource
```

Create AI Router API key

Create a new AI Router API key, optionally with daily and monthly spend caps in credits (1 credit = $0.01), blocked models and an expiry date.  The response contains the plaintext key in `api_key`. Store it securely: pass it as a Bearer token in the `Authorization` header of your AI Router requests. The first key of an account becomes its default key. An account can have up to 256 keys.  Use this endpoint to give an application or teammate its own key to the AI Router.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterAPIKeysApi(config: $config);
$aIRouterV1KeyStoreRequest = new \Hostinger\Model\AIRouterV1KeyStoreRequest(); // \Hostinger\Model\AIRouterV1KeyStoreRequest

try {
    $result = $apiInstance->createAIRouterAPIKeyV1($aIRouterV1KeyStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterAPIKeysApi->createAIRouterAPIKeyV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **aIRouterV1KeyStoreRequest** | [**\Hostinger\Model\AIRouterV1KeyStoreRequest**](../Model/AIRouterV1KeyStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\AIRouterV1KeyKeySecretResource**](../Model/AIRouterV1KeyKeySecretResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAIRouterAPIKeyV1()`

```php
deleteAIRouterAPIKeyV1($keyId): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete AI Router API key

Delete a specified AI Router API key.  The key stops working immediately: every request made with it is rejected from then on. This cannot be undone, and a deleted key cannot be restored. Create a new key if you need access again.  Use this endpoint to revoke a key that is no longer needed or may have leaked.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterAPIKeysApi(config: $config);
$keyId = 42; // int | AI Router API key ID

try {
    $result = $apiInstance->deleteAIRouterAPIKeyV1($keyId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterAPIKeysApi->deleteAIRouterAPIKeyV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyId** | **int**| AI Router API key ID | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAIRouterAPIKeysV1()`

```php
getAIRouterAPIKeysV1(): \Hostinger\Model\AIRouterV1KeyKeyResource[]
```

Get AI Router API keys

Retrieve all AI Router API keys of your account, newest first, with their spend caps, blocked models and expiry. Plaintext keys are never included; each key shows a masked version for display.  Use this endpoint to review the keys that can call the AI Router and the limits set on each.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterAPIKeysApi(config: $config);

try {
    $result = $apiInstance->getAIRouterAPIKeysV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterAPIKeysApi->getAIRouterAPIKeysV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\AIRouterV1KeyKeyResource[]**](../Model/AIRouterV1KeyKeyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revealAIRouterAPIKeyV1()`

```php
revealAIRouterAPIKeyV1($keyId): \Hostinger\Model\AIRouterV1KeyKeySecretResource
```

Reveal AI Router API key

Retrieve the plaintext value of a specified AI Router API key in `api_key`.  Returns 404 when the key does not exist or its plaintext value is not stored. A key without a stored plaintext value has `masked_api_key` set to `null` in the key list; rotate it to get a new plaintext value.  Use this endpoint to copy an existing key into another application or integration.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterAPIKeysApi(config: $config);
$keyId = 42; // int | AI Router API key ID

try {
    $result = $apiInstance->revealAIRouterAPIKeyV1($keyId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterAPIKeysApi->revealAIRouterAPIKeyV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyId** | **int**| AI Router API key ID | |

### Return type

[**\Hostinger\Model\AIRouterV1KeyKeySecretResource**](../Model/AIRouterV1KeyKeySecretResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `rotateAIRouterAPIKeyV1()`

```php
rotateAIRouterAPIKeyV1($keyId): \Hostinger\Model\AIRouterV1KeyKeySecretResource
```

Rotate AI Router API key

Generate a new plaintext value for a specified AI Router API key, keeping its name, limits and ID.  The current key stops working immediately: every request made with it is rejected from then on. This cannot be undone, and the old key cannot be restored. The response contains the new plaintext key in `api_key`; update every application that used the old key.  Use this endpoint to replace a key that may have leaked.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterAPIKeysApi(config: $config);
$keyId = 42; // int | AI Router API key ID

try {
    $result = $apiInstance->rotateAIRouterAPIKeyV1($keyId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterAPIKeysApi->rotateAIRouterAPIKeyV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyId** | **int**| AI Router API key ID | |

### Return type

[**\Hostinger\Model\AIRouterV1KeyKeySecretResource**](../Model/AIRouterV1KeyKeySecretResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAIRouterAPIKeyLimitsV1()`

```php
setAIRouterAPIKeyLimitsV1($keyId, $aIRouterV1KeyUpdateRequest): \Hostinger\Model\AIRouterV1KeyKeyResource
```

Set AI Router API key limits

Set the limits of a specified AI Router API key: its daily and monthly spend caps in credits (1 credit = $0.01), blocked models, expiry date, whether it is the default key and whether unsupported request parameters are stripped.  Only the fields you send are changed. Send `null` to clear a cap, the blocked models or the expiry. A key's name cannot be changed.  Use this endpoint to cap spending or restrict models on an existing key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AIRouterAPIKeysApi(config: $config);
$keyId = 42; // int | AI Router API key ID
$aIRouterV1KeyUpdateRequest = new \Hostinger\Model\AIRouterV1KeyUpdateRequest(); // \Hostinger\Model\AIRouterV1KeyUpdateRequest

try {
    $result = $apiInstance->setAIRouterAPIKeyLimitsV1($keyId, $aIRouterV1KeyUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIRouterAPIKeysApi->setAIRouterAPIKeyLimitsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyId** | **int**| AI Router API key ID | |
| **aIRouterV1KeyUpdateRequest** | [**\Hostinger\Model\AIRouterV1KeyUpdateRequest**](../Model/AIRouterV1KeyUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\AIRouterV1KeyKeyResource**](../Model/AIRouterV1KeyKeyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
