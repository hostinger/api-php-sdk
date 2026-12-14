# Hostinger\EcommerceShippingApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAShippingRateV1()**](EcommerceShippingApi.md#createAShippingRateV1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates | Create a shipping rate |
| [**createAShippingZoneV1()**](EcommerceShippingApi.md#createAShippingZoneV1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping/zones | Create a shipping zone |
| [**deleteAShippingRateV1()**](EcommerceShippingApi.md#deleteAShippingRateV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates/{rate_id} | Delete a shipping rate |
| [**deleteAShippingZoneV1()**](EcommerceShippingApi.md#deleteAShippingZoneV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id} | Delete a shipping zone |
| [**listShippingProvidersV1()**](EcommerceShippingApi.md#listShippingProvidersV1) | **GET** /api/ecommerce/v1/stores/{store_id}/shipping/providers | List shipping providers |
| [**listShippingZonesV1()**](EcommerceShippingApi.md#listShippingZonesV1) | **GET** /api/ecommerce/v1/stores/{store_id}/shipping/zones | List shipping zones |
| [**setStoreShippingV1()**](EcommerceShippingApi.md#setStoreShippingV1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping | Set store shipping |
| [**updateAShippingRateV1()**](EcommerceShippingApi.md#updateAShippingRateV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates/{rate_id} | Update a shipping rate |
| [**updateAShippingZoneV1()**](EcommerceShippingApi.md#updateAShippingZoneV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id} | Update a shipping zone |


## `createAShippingRateV1()`

```php
createAShippingRateV1($storeId, $zoneId, $ecommerceV1ShippingRateStoreRequest): \Hostinger\Model\EcommerceV1ShippingRateRateCreationResource
```

Create a shipping rate

Add a flat shipping rate to a shipping zone. Shoppers in the zone's countries can pick it at checkout. Amounts are in the smallest unit of the zone currency and weights in grams. Limit the rate to a cart subtotal range or a cart weight range, not both. `preselected: true` makes it the default and clears the default from other rates whose subtotal range overlaps. Carrier rates use a `provider_id` from the shipping providers list; prices calculated by a carrier at checkout are not supported. 400 codes: shipping_rate_provider_unavailable. 404: shipping_zone_not_found. 409: shipping_rate_limit_reached (a zone holds at most 25 rates). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$zoneId = reg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Shipping zone ID from the shipping zones list.
$ecommerceV1ShippingRateStoreRequest = new \Hostinger\Model\EcommerceV1ShippingRateStoreRequest(); // \Hostinger\Model\EcommerceV1ShippingRateStoreRequest

try {
    $result = $apiInstance->createAShippingRateV1($storeId, $zoneId, $ecommerceV1ShippingRateStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->createAShippingRateV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **zoneId** | **string**| Shipping zone ID from the shipping zones list. | |
| **ecommerceV1ShippingRateStoreRequest** | [**\Hostinger\Model\EcommerceV1ShippingRateStoreRequest**](../Model/EcommerceV1ShippingRateStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ShippingRateRateCreationResource**](../Model/EcommerceV1ShippingRateRateCreationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAShippingZoneV1()`

```php
createAShippingZoneV1($storeId, $ecommerceV1ShippingZoneStoreRequest): \Hostinger\Model\EcommerceV1ShippingZoneZoneCreationResource
```

Create a shipping zone

Create a shipping zone for countries or provinces no zone of the store covers yet, with one flat rate at `price` charged in the store's default currency. Omit `provinces` to cover the whole country. Other zones are not changed. A country or province can belong to only one zone: one already covered returns 409 shipping_zone_country_taken and nothing is created; list the shipping zones to see which zone covers it. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1ShippingZoneStoreRequest = new \Hostinger\Model\EcommerceV1ShippingZoneStoreRequest(); // \Hostinger\Model\EcommerceV1ShippingZoneStoreRequest

try {
    $result = $apiInstance->createAShippingZoneV1($storeId, $ecommerceV1ShippingZoneStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->createAShippingZoneV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1ShippingZoneStoreRequest** | [**\Hostinger\Model\EcommerceV1ShippingZoneStoreRequest**](../Model/EcommerceV1ShippingZoneStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ShippingZoneZoneCreationResource**](../Model/EcommerceV1ShippingZoneZoneCreationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAShippingRateV1()`

```php
deleteAShippingRateV1($storeId, $zoneId, $rateId): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete a shipping rate

Remove a rate from a shipping zone so shoppers can no longer pick it at checkout; placed orders keep their shipping. The removal is permanent. A zone must keep at least one rate: removing its last rate returns 409 shipping_rate_last, so create the replacement rate first. 409 shipping_rate_provider_managed: the rate belongs to a provider changed only in the store admin. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$zoneId = reg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Shipping zone ID from the shipping zones list.
$rateId = so_01K4A6J01SV40DT2NJM1H4CEV8; // string | Shipping rate ID from the zone `rates` in the shipping zones list.

try {
    $result = $apiInstance->deleteAShippingRateV1($storeId, $zoneId, $rateId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->deleteAShippingRateV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **zoneId** | **string**| Shipping zone ID from the shipping zones list. | |
| **rateId** | **string**| Shipping rate ID from the zone &#x60;rates&#x60; in the shipping zones list. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAShippingZoneV1()`

```php
deleteAShippingZoneV1($storeId, $zoneId): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete a shipping zone

Delete a shipping zone together with all of its rates; they cannot be restored. Shoppers in its countries can no longer check out unless another zone covers them. Placed orders keep their shipping. The store's last zone cannot be deleted (409 shipping_zone_last). Deleting an already deleted zone succeeds. To stop shipping to only some countries, update the zone instead. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$zoneId = reg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Shipping zone ID from the shipping zones list.

try {
    $result = $apiInstance->deleteAShippingZoneV1($storeId, $zoneId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->deleteAShippingZoneV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **zoneId** | **string**| Shipping zone ID from the shipping zones list. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listShippingProvidersV1()`

```php
listShippingProvidersV1($storeId): \Hostinger\Model\EcommerceV1ShippingProviderProviderListResource
```

List shipping providers

List who can deliver a shipping rate of this store: `manual` (the store's own rate) and the carriers available for the store's country, e.g. Omniva or LP Express. Pass an `id` as `provider_id` when creating or updating a shipping rate. Connecting a carrier account is done in the store admin.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->listShippingProvidersV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->listShippingProvidersV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1ShippingProviderProviderListResource**](../Model/EcommerceV1ShippingProviderProviderListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listShippingZonesV1()`

```php
listShippingZonesV1($storeId, $page): \Hostinger\Model\EcommerceListShippingZonesV1200Response
```

List shipping zones

List the store's shipping zones, oldest first: the countries each ships to and its rates with price, subtotal and weight conditions and default selection. Use it to see where the store ships and at what cost, and to get zone and rate IDs. A rate with a non-null `managed_by` from a provider the shipping providers list does not return is changed only in the store admin. Amounts are in the smallest currency unit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$page = 1; // int | Page number

try {
    $result = $apiInstance->listShippingZonesV1($storeId, $page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->listShippingZonesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **page** | **int**| Page number | [optional] |

### Return type

[**\Hostinger\Model\EcommerceListShippingZonesV1200Response**](../Model/EcommerceListShippingZonesV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setStoreShippingV1()`

```php
setStoreShippingV1($storeId, $ecommerceV1ShippingSetShippingRequest): \Hostinger\Model\EcommerceV1ShippingShippingResource
```

Set store shipping

Set the flat-rate shipping price for a store, creating the shipping zone if it does not exist yet.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to configure shipping for.
$ecommerceV1ShippingSetShippingRequest = new \Hostinger\Model\EcommerceV1ShippingSetShippingRequest(); // \Hostinger\Model\EcommerceV1ShippingSetShippingRequest

try {
    $result = $apiInstance->setStoreShippingV1($storeId, $ecommerceV1ShippingSetShippingRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->setStoreShippingV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to configure shipping for. | |
| **ecommerceV1ShippingSetShippingRequest** | [**\Hostinger\Model\EcommerceV1ShippingSetShippingRequest**](../Model/EcommerceV1ShippingSetShippingRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ShippingShippingResource**](../Model/EcommerceV1ShippingShippingResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAShippingRateV1()`

```php
updateAShippingRateV1($storeId, $zoneId, $rateId, $ecommerceV1ShippingRateUpdateRequest): \Hostinger\Model\EcommerceV1ShippingRateRateResponseResource
```

Update a shipping rate

Change a rate of a shipping zone. Omitted fields keep their value. The subtotal and weight conditions are replaced as a whole when any of them is sent: send every condition the rate should keep, because an omitted one is removed and the rate is then offered to more carts. Amounts are in the smallest currency unit, weights in grams. 400 codes: shipping_rate_provider_unavailable, shipping_rate_name_required (moving a carrier rate to `manual` without a name). 404: shipping_zone_not_found, shipping_rate_not_found. 409: shipping_rate_provider_managed (the rate belongs to a provider changed only in the store admin). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$zoneId = reg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Shipping zone ID from the shipping zones list.
$rateId = so_01K4A6J01SV40DT2NJM1H4CEV8; // string | Shipping rate ID from the zone `rates` in the shipping zones list.
$ecommerceV1ShippingRateUpdateRequest = new \Hostinger\Model\EcommerceV1ShippingRateUpdateRequest(); // \Hostinger\Model\EcommerceV1ShippingRateUpdateRequest

try {
    $result = $apiInstance->updateAShippingRateV1($storeId, $zoneId, $rateId, $ecommerceV1ShippingRateUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->updateAShippingRateV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **zoneId** | **string**| Shipping zone ID from the shipping zones list. | |
| **rateId** | **string**| Shipping rate ID from the zone &#x60;rates&#x60; in the shipping zones list. | |
| **ecommerceV1ShippingRateUpdateRequest** | [**\Hostinger\Model\EcommerceV1ShippingRateUpdateRequest**](../Model/EcommerceV1ShippingRateUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ShippingRateRateResponseResource**](../Model/EcommerceV1ShippingRateRateResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAShippingZoneV1()`

```php
updateAShippingZoneV1($storeId, $zoneId, $ecommerceV1ShippingZoneUpdateRequest): \Hostinger\Model\EcommerceV1ShippingZoneZoneResponseResource
```

Update a shipping zone

Rename a shipping zone, replace its countries, or both; its rates stay unchanged. `countries` replaces the zone's whole list: a country or province left out stops shipping through this zone, and shoppers there can no longer check out unless another zone covers it. Send the zone's current countries with the change applied. A country or province another zone covers returns 409 shipping_zone_country_taken and nothing changes; remove it from that zone first. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceShippingApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$zoneId = reg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Shipping zone ID from the shipping zones list.
$ecommerceV1ShippingZoneUpdateRequest = new \Hostinger\Model\EcommerceV1ShippingZoneUpdateRequest(); // \Hostinger\Model\EcommerceV1ShippingZoneUpdateRequest

try {
    $result = $apiInstance->updateAShippingZoneV1($storeId, $zoneId, $ecommerceV1ShippingZoneUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceShippingApi->updateAShippingZoneV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **zoneId** | **string**| Shipping zone ID from the shipping zones list. | |
| **ecommerceV1ShippingZoneUpdateRequest** | [**\Hostinger\Model\EcommerceV1ShippingZoneUpdateRequest**](../Model/EcommerceV1ShippingZoneUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ShippingZoneZoneResponseResource**](../Model/EcommerceV1ShippingZoneZoneResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
