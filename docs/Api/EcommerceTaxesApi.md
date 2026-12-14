# Hostinger\EcommerceTaxesApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createATaxRegionV1()**](EcommerceTaxesApi.md#createATaxRegionV1) | **POST** /api/ecommerce/v1/stores/{store_id}/tax-regions | Create a tax region |
| [**deleteATaxRegionV1()**](EcommerceTaxesApi.md#deleteATaxRegionV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id} | Delete a tax region |
| [**listTaxRegionCountriesV1()**](EcommerceTaxesApi.md#listTaxRegionCountriesV1) | **GET** /api/ecommerce/v1/stores/{store_id}/tax-regions/countries | List tax region countries |
| [**listTaxRegionsV1()**](EcommerceTaxesApi.md#listTaxRegionsV1) | **GET** /api/ecommerce/v1/stores/{store_id}/tax-regions | List tax regions |
| [**setATaxRegionRateV1()**](EcommerceTaxesApi.md#setATaxRegionRateV1) | **PUT** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id}/tax-rate | Set a tax region rate |
| [**updateATaxRegionV1()**](EcommerceTaxesApi.md#updateATaxRegionV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id} | Update a tax region |


## `createATaxRegionV1()`

```php
createATaxRegionV1($storeId, $ecommerceV1TaxStoreRequest): \Hostinger\Model\EcommerceV1TaxTaxRegionCreationResource
```

Create a tax region

Create a tax region for countries no other region of the store covers, with codes from the tax region countries list. The region charges no tax until its rate is set. 400: a country not allowed in tax regions (tax_region_country_not_allowed), or a country or province already in another region. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceTaxesApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1TaxStoreRequest = new \Hostinger\Model\EcommerceV1TaxStoreRequest(); // \Hostinger\Model\EcommerceV1TaxStoreRequest

try {
    $result = $apiInstance->createATaxRegionV1($storeId, $ecommerceV1TaxStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceTaxesApi->createATaxRegionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1TaxStoreRequest** | [**\Hostinger\Model\EcommerceV1TaxStoreRequest**](../Model/EcommerceV1TaxStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1TaxTaxRegionCreationResource**](../Model/EcommerceV1TaxTaxRegionCreationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteATaxRegionV1()`

```php
deleteATaxRegionV1($storeId, $taxRegionId): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete a tax region

Delete a tax region and its rate; it cannot be restored. Open checkouts from its countries stop being taxed until another region covers them. Placed orders keep their tax.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceTaxesApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$taxRegionId = txreg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Tax region ID from the tax regions list.

try {
    $result = $apiInstance->deleteATaxRegionV1($storeId, $taxRegionId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceTaxesApi->deleteATaxRegionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **taxRegionId** | **string**| Tax region ID from the tax regions list. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listTaxRegionCountriesV1()`

```php
listTaxRegionCountriesV1($storeId): \Hostinger\Model\EcommerceV1TaxTaxRegionCountryListResource
```

List tax region countries

List the countries a tax region can contain, each with the province codes to send for it. For a country with a non-empty `provinces` list send the province codes the region covers; otherwise send `provinces: []`. The list does not exclude countries another region already covers.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceTaxesApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->listTaxRegionCountriesV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceTaxesApi->listTaxRegionCountriesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1TaxTaxRegionCountryListResource**](../Model/EcommerceV1TaxTaxRegionCountryListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listTaxRegionsV1()`

```php
listTaxRegionsV1($storeId): \Hostinger\Model\EcommerceV1TaxTaxRegionListResource
```

List tax regions

List all of the store's tax regions. A tax region is a named group of countries, or of provinces such as `us-ca`, that share one tax rate; a shopper is taxed by the region covering their billing country, and shoppers outside every region pay no tax. Each region returns its countries and `tax_rates` (empty when no rate is set). A country or province belongs to at most one region.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceTaxesApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->listTaxRegionsV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceTaxesApi->listTaxRegionsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1TaxTaxRegionListResource**](../Model/EcommerceV1TaxTaxRegionListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setATaxRegionRateV1()`

```php
setATaxRegionRateV1($storeId, $taxRegionId, $ecommerceV1TaxSetRateRequest): \Hostinger\Model\EcommerceV1TaxTaxRegionResponseResource
```

Set a tax region rate

Set the rate shoppers from a tax region pay. A region has one rate: this creates it when the region has none and otherwise replaces its code and rate. Open checkouts pick up the new rate when their items, address, discounts or shipping change; placed orders keep their tax. To stop charging tax in a region, delete it. 409 tax_region_has_multiple_tax_rates: the region already has more than one rate; delete and recreate it. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceTaxesApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$taxRegionId = txreg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Tax region ID from the tax regions list.
$ecommerceV1TaxSetRateRequest = new \Hostinger\Model\EcommerceV1TaxSetRateRequest(); // \Hostinger\Model\EcommerceV1TaxSetRateRequest

try {
    $result = $apiInstance->setATaxRegionRateV1($storeId, $taxRegionId, $ecommerceV1TaxSetRateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceTaxesApi->setATaxRegionRateV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **taxRegionId** | **string**| Tax region ID from the tax regions list. | |
| **ecommerceV1TaxSetRateRequest** | [**\Hostinger\Model\EcommerceV1TaxSetRateRequest**](../Model/EcommerceV1TaxSetRateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1TaxTaxRegionResponseResource**](../Model/EcommerceV1TaxTaxRegionResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateATaxRegionV1()`

```php
updateATaxRegionV1($storeId, $taxRegionId, $ecommerceV1TaxUpdateRequest): \Hostinger\Model\EcommerceV1TaxTaxRegionResponseResource
```

Update a tax region

Rename a tax region and replace its countries. `countries` replaces the saved list: a country or province left out is removed from the region and its shoppers stop paying tax until another region covers it. Read the region first and send its full list with the change applied. The region's tax rate is kept. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceTaxesApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$taxRegionId = txreg_01K4A6J01SV40DT2NJM1H4CEV8; // string | Tax region ID from the tax regions list.
$ecommerceV1TaxUpdateRequest = new \Hostinger\Model\EcommerceV1TaxUpdateRequest(); // \Hostinger\Model\EcommerceV1TaxUpdateRequest

try {
    $result = $apiInstance->updateATaxRegionV1($storeId, $taxRegionId, $ecommerceV1TaxUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceTaxesApi->updateATaxRegionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **taxRegionId** | **string**| Tax region ID from the tax regions list. | |
| **ecommerceV1TaxUpdateRequest** | [**\Hostinger\Model\EcommerceV1TaxUpdateRequest**](../Model/EcommerceV1TaxUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1TaxTaxRegionResponseResource**](../Model/EcommerceV1TaxTaxRegionResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
