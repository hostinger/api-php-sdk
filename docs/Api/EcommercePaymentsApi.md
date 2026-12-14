# Hostinger\EcommercePaymentsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAPaymentProviderConnectLinkV1()**](EcommercePaymentsApi.md#createAPaymentProviderConnectLinkV1) | **POST** /api/ecommerce/v1/stores/{store_id}/payment-providers/{provider_id}/connect-link | Create a payment provider connect link |
| [**disableTestPaymentMethodV1()**](EcommercePaymentsApi.md#disableTestPaymentMethodV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/payment-methods/test | Disable test payment method |
| [**enableManualPaymentMethodV1()**](EcommercePaymentsApi.md#enableManualPaymentMethodV1) | **POST** /api/ecommerce/v1/stores/{store_id}/payment-methods/manual | Enable manual payment method |
| [**listStorePaymentProvidersV1()**](EcommercePaymentsApi.md#listStorePaymentProvidersV1) | **GET** /api/ecommerce/v1/stores/{store_id}/payment-providers | List store payment providers |
| [**removeAPaymentMethodV1()**](EcommercePaymentsApi.md#removeAPaymentMethodV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/payment-providers/{store_payment_provider_id} | Remove a payment method |
| [**updateAPaymentMethodV1()**](EcommercePaymentsApi.md#updateAPaymentMethodV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/payment-providers/{store_payment_provider_id} | Update a payment method |


## `createAPaymentProviderConnectLinkV1()`

```php
createAPaymentProviderConnectLinkV1($storeId, $providerId): \Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderConnectLinkResource
```

Create a payment provider connect link

Create an onboarding link for connecting a payment gateway to the store. Returns the gateway onboarding URL for the merchant to open and a deep-link into the store admin.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommercePaymentsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to connect the payment provider to.
$providerId = stripe; // string | The ID of the payment gateway to connect, e.g. stripe.

try {
    $result = $apiInstance->createAPaymentProviderConnectLinkV1($storeId, $providerId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommercePaymentsApi->createAPaymentProviderConnectLinkV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to connect the payment provider to. | |
| **providerId** | **string**| The ID of the payment gateway to connect, e.g. stripe. | |

### Return type

[**\Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderConnectLinkResource**](../Model/EcommerceV1PaymentProviderPaymentProviderConnectLinkResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `disableTestPaymentMethodV1()`

```php
disableTestPaymentMethodV1($storeId): \Hostinger\Model\EcommerceV1PaymentTestPaymentResource
```

Disable test payment method

Disable the test payment method so shoppers can no longer place orders without paying. The owner can enable it again in the store admin. 404 when the store has no test payment method.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommercePaymentsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->disableTestPaymentMethodV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommercePaymentsApi->disableTestPaymentMethodV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1PaymentTestPaymentResource**](../Model/EcommerceV1PaymentTestPaymentResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableManualPaymentMethodV1()`

```php
enableManualPaymentMethodV1($storeId, $ecommerceV1PaymentEnableManualPaymentRequest): \Hostinger\Model\EcommerceV1PaymentManualPaymentResource
```

Enable manual payment method

Enable a manual payment method so the store can accept orders without an online payment provider.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommercePaymentsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to enable manual payment for.
$ecommerceV1PaymentEnableManualPaymentRequest = new \Hostinger\Model\EcommerceV1PaymentEnableManualPaymentRequest(); // \Hostinger\Model\EcommerceV1PaymentEnableManualPaymentRequest

try {
    $result = $apiInstance->enableManualPaymentMethodV1($storeId, $ecommerceV1PaymentEnableManualPaymentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommercePaymentsApi->enableManualPaymentMethodV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to enable manual payment for. | |
| **ecommerceV1PaymentEnableManualPaymentRequest** | [**\Hostinger\Model\EcommerceV1PaymentEnableManualPaymentRequest**](../Model/EcommerceV1PaymentEnableManualPaymentRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1PaymentManualPaymentResource**](../Model/EcommerceV1PaymentManualPaymentResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listStorePaymentProvidersV1()`

```php
listStorePaymentProvidersV1($storeId, $includeCurrencyUnsupported): \Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderListResource
```

List store payment providers

List a store's payment providers, split into providers already connected to the store and gateways available to install. Never exposes gateway credentials, secrets, or configuration.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommercePaymentsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to list payment providers for.
$includeCurrencyUnsupported = true; // bool | Include gateways that do not support the store currency in the available list.

try {
    $result = $apiInstance->listStorePaymentProvidersV1($storeId, $includeCurrencyUnsupported);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommercePaymentsApi->listStorePaymentProvidersV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to list payment providers for. | |
| **includeCurrencyUnsupported** | **bool**| Include gateways that do not support the store currency in the available list. | [optional] |

### Return type

[**\Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderListResource**](../Model/EcommerceV1PaymentProviderPaymentProviderListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeAPaymentMethodV1()`

```php
removeAPaymentMethodV1($storeId, $storePaymentProviderId): \Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderDeletedResource
```

Remove a payment method

Remove one of the store's payment methods so shoppers can no longer pay with it. A removed gateway such as Stripe is disconnected and only the owner can reconnect it; a removed manual method loses its title and instructions. This cannot be undone. Removing the last method that can take money returns 409; the test method never counts as one. `store_can_take_payments: false` in the response means the store can no longer take money. 502: a gateway account status could not be read, so nothing was removed; retry shortly. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommercePaymentsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$storePaymentProviderId = storepp_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Payment method ID (`storepp_…`) from `connected[].id` in the payment providers list.

try {
    $result = $apiInstance->removeAPaymentMethodV1($storeId, $storePaymentProviderId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommercePaymentsApi->removeAPaymentMethodV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **storePaymentProviderId** | **string**| Payment method ID (&#x60;storepp_…&#x60;) from &#x60;connected[].id&#x60; in the payment providers list. | |

### Return type

[**\Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderDeletedResource**](../Model/EcommerceV1PaymentProviderPaymentProviderDeletedResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAPaymentMethodV1()`

```php
updateAPaymentMethodV1($storeId, $storePaymentProviderId, $ecommerceV1PaymentProviderUpdateRequest): \Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderUpdateResource
```

Update a payment method

Change settings on one of the store's payment methods. Send only the fields to change. `title`, `description` and `method_type` apply to manual methods only; `express_checkout_enabled` and `apple_pay_enabled` apply to Stripe only; any other mix returns 400. Switching express checkout on also switches Apple Pay on, and Apple Pay cannot be on while express checkout is off (409). Apple Pay shows only on store domains Apple has verified; sending `apple_pay_enabled: true` again registers the domains in `apple_pay.inactive_domains` again. It does not switch a method on or off and cannot change gateway credentials or accounts. 502: Stripe could not complete the payment domain setup; retry shortly. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommercePaymentsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$storePaymentProviderId = storepp_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Payment method ID (`storepp_…`) from `connected[].id` in the payment providers list.
$ecommerceV1PaymentProviderUpdateRequest = new \Hostinger\Model\EcommerceV1PaymentProviderUpdateRequest(); // \Hostinger\Model\EcommerceV1PaymentProviderUpdateRequest

try {
    $result = $apiInstance->updateAPaymentMethodV1($storeId, $storePaymentProviderId, $ecommerceV1PaymentProviderUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommercePaymentsApi->updateAPaymentMethodV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **storePaymentProviderId** | **string**| Payment method ID (&#x60;storepp_…&#x60;) from &#x60;connected[].id&#x60; in the payment providers list. | |
| **ecommerceV1PaymentProviderUpdateRequest** | [**\Hostinger\Model\EcommerceV1PaymentProviderUpdateRequest**](../Model/EcommerceV1PaymentProviderUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1PaymentProviderPaymentProviderUpdateResource**](../Model/EcommerceV1PaymentProviderPaymentProviderUpdateResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
