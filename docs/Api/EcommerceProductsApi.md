# Hostinger\EcommerceProductsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**changeProductTypeV1()**](EcommerceProductsApi.md#changeProductTypeV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/change-type | Change product type |
| [**createAProductImageUploadURLV1()**](EcommerceProductsApi.md#createAProductImageUploadURLV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/{product_id}/images/upload-url | Create a product image upload URL |
| [**createDigitalProductV1()**](EcommerceProductsApi.md#createDigitalProductV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/digital | Create digital product |
| [**createPhysicalProductV1()**](EcommerceProductsApi.md#createPhysicalProductV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/physical | Create physical product |
| [**createProductExportLinkV1()**](EcommerceProductsApi.md#createProductExportLinkV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/export-url | Create product export link |
| [**deleteAProductV1()**](EcommerceProductsApi.md#deleteAProductV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/products/{product_id} | Delete a product |
| [**listProductsV1()**](EcommerceProductsApi.md#listProductsV1) | **GET** /api/ecommerce/v1/stores/{store_id}/products | List products |
| [**previewProductTypeChangeV1()**](EcommerceProductsApi.md#previewProductTypeChangeV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/change-type/preview | Preview product type change |
| [**sortAllProductsV1()**](EcommerceProductsApi.md#sortAllProductsV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/orders/batch | Sort all products |
| [**updateAProductV1()**](EcommerceProductsApi.md#updateAProductV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/products/{product_id} | Update a product |
| [**uploadAndAttachAProductImageV1()**](EcommerceProductsApi.md#uploadAndAttachAProductImageV1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/{product_id}/images | Upload and attach a product image |


## `changeProductTypeV1()`

```php
changeProductTypeV1($storeId, $ecommerceV1ProductChangeProductTypeRequest): \Hostinger\Model\EcommerceV1ProductProductTypeChangeResource
```

Change product type

Change existing products between physical, service and digital, keeping their ID, name, description, media, prices and links. Changes all listed products or none: if any is blocked (more than one variant to digital, a free price to physical or service) nothing changes and 400 product_type_change_blocked is returned; preview the change first to see the reasons per product. Products leave sales channels that do not sell the new type, and a product turning digital without a file becomes Inactive. Booking, subscription, print on demand, gift card and donation products are not supported. 402 product_type_not_allowed: the store's plan does not allow the type. 409 product_type_change_conflict: a product changed type at the same time; retry. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1ProductChangeProductTypeRequest = new \Hostinger\Model\EcommerceV1ProductChangeProductTypeRequest(); // \Hostinger\Model\EcommerceV1ProductChangeProductTypeRequest

try {
    $result = $apiInstance->changeProductTypeV1($storeId, $ecommerceV1ProductChangeProductTypeRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->changeProductTypeV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1ProductChangeProductTypeRequest** | [**\Hostinger\Model\EcommerceV1ProductChangeProductTypeRequest**](../Model/EcommerceV1ProductChangeProductTypeRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductTypeChangeResource**](../Model/EcommerceV1ProductProductTypeChangeResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAProductImageUploadURLV1()`

```php
createAProductImageUploadURLV1($storeId, $productId): \Hostinger\Model\EcommerceV1ProductProductImageUploadUrlResource
```

Create a product image upload URL

Returns a signed URL to upload a product image to (multipart/form-data POST). Then call the attach-image endpoint with the returned object_name to scan and attach it to the product.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store the product belongs to.
$productId = prod_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the product the image will be attached to.

try {
    $result = $apiInstance->createAProductImageUploadURLV1($storeId, $productId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->createAProductImageUploadURLV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store the product belongs to. | |
| **productId** | **string**| The ID of the product the image will be attached to. | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductImageUploadUrlResource**](../Model/EcommerceV1ProductProductImageUploadUrlResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createDigitalProductV1()`

```php
createDigitalProductV1($storeId, $ecommerceV1ProductCreateDigitalProductRequest): \Hostinger\Model\EcommerceV1ProductProductCreationResource
```

Create digital product

Create a published digital product with a single variant and an optional external download link.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to create the product in.
$ecommerceV1ProductCreateDigitalProductRequest = new \Hostinger\Model\EcommerceV1ProductCreateDigitalProductRequest(); // \Hostinger\Model\EcommerceV1ProductCreateDigitalProductRequest

try {
    $result = $apiInstance->createDigitalProductV1($storeId, $ecommerceV1ProductCreateDigitalProductRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->createDigitalProductV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to create the product in. | |
| **ecommerceV1ProductCreateDigitalProductRequest** | [**\Hostinger\Model\EcommerceV1ProductCreateDigitalProductRequest**](../Model/EcommerceV1ProductCreateDigitalProductRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductCreationResource**](../Model/EcommerceV1ProductProductCreationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createPhysicalProductV1()`

```php
createPhysicalProductV1($storeId, $ecommerceV1ProductCreatePhysicalProductRequest): \Hostinger\Model\EcommerceV1ProductProductCreationResource
```

Create physical product

Create a published physical product with a single variant priced in the store currency.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to create the product in.
$ecommerceV1ProductCreatePhysicalProductRequest = new \Hostinger\Model\EcommerceV1ProductCreatePhysicalProductRequest(); // \Hostinger\Model\EcommerceV1ProductCreatePhysicalProductRequest

try {
    $result = $apiInstance->createPhysicalProductV1($storeId, $ecommerceV1ProductCreatePhysicalProductRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->createPhysicalProductV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to create the product in. | |
| **ecommerceV1ProductCreatePhysicalProductRequest** | [**\Hostinger\Model\EcommerceV1ProductCreatePhysicalProductRequest**](../Model/EcommerceV1ProductCreatePhysicalProductRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductCreationResource**](../Model/EcommerceV1ProductProductCreationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createProductExportLinkV1()`

```php
createProductExportLinkV1($storeId): \Hostinger\Model\EcommerceV1ProductProductExportUrlResource
```

Create product export link

Create a download link for a CSV of every product in the store, in any status or type, with one row per variant, for a backup, a spreadsheet copy or moving the catalogue elsewhere. The export always covers the whole store and cannot be filtered; editing the file changes nothing in the store. The link works for 15 minutes and at most 3 downloads. 429 product_export_cooldown: an export link was created moments ago or an export is downloading; try again later instead of retrying in a loop. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->createProductExportLinkV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->createProductExportLinkV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductExportUrlResource**](../Model/EcommerceV1ProductProductExportUrlResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAProductV1()`

```php
deleteAProductV1($storeId, $productId): \Hostinger\Model\EcommerceV1ProductProductDeletedResource
```

Delete a product

Delete a product and its variants from the store. A subscription product with active subscribers is archived instead of deleted so its data stays available.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store that owns the product.
$productId = prod_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the product to delete.

try {
    $result = $apiInstance->deleteAProductV1($storeId, $productId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->deleteAProductV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store that owns the product. | |
| **productId** | **string**| The ID of the product to delete. | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductDeletedResource**](../Model/EcommerceV1ProductProductDeletedResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listProductsV1()`

```php
listProductsV1($storeId, $productIds, $status, $q, $include, $page): \Hostinger\Model\EcommerceListProductsV1200Response
```

List products

List a store's products newest first as lean summaries (name, status, thumbnail, variant count and price range). Prices are integers in the smallest currency unit and live on variants. Filter by status, free text or a set of product ids. Use include=variants to embed each product's variants with prices and inventory, and include=media to embed its media.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to list products for.
$productIds = array('productIds_example'); // string[] | Restrict to these product ids. Doubles as a single-product lookup. Up to 200 ids.
$status = array('status_example'); // string[] | Product statuses to include.
$q = blue shirt; // string | Free-text search over product title and SKU.
$include = array('include_example'); // string[] | Opt-in heavy data: \"variants\" embeds each product's variants; \"media\" embeds its media.
$page = 1; // int | Page number

try {
    $result = $apiInstance->listProductsV1($storeId, $productIds, $status, $q, $include, $page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->listProductsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to list products for. | |
| **productIds** | [**string[]**](../Model/string.md)| Restrict to these product ids. Doubles as a single-product lookup. Up to 200 ids. | [optional] |
| **status** | [**string[]**](../Model/string.md)| Product statuses to include. | [optional] |
| **q** | **string**| Free-text search over product title and SKU. | [optional] |
| **include** | [**string[]**](../Model/string.md)| Opt-in heavy data: \&quot;variants\&quot; embeds each product&#39;s variants; \&quot;media\&quot; embeds its media. | [optional] |
| **page** | **int**| Page number | [optional] |

### Return type

[**\Hostinger\Model\EcommerceListProductsV1200Response**](../Model/EcommerceListProductsV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewProductTypeChangeV1()`

```php
previewProductTypeChangeV1($storeId, $ecommerceV1ProductChangeProductTypeRequest): \Hostinger\Model\EcommerceV1ProductProductTypeChangePreviewResource
```

Preview product type change

Show, without changing anything, what changing products between physical, service and digital would do: which are blocked and why, which become Inactive, which sales channels they leave and which data stays stored but unused. Call it before changing the type. Booking, subscription, print on demand, gift card and donation products are not supported. 402 product_type_not_allowed: the store's plan does not allow the type. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1ProductChangeProductTypeRequest = new \Hostinger\Model\EcommerceV1ProductChangeProductTypeRequest(); // \Hostinger\Model\EcommerceV1ProductChangeProductTypeRequest

try {
    $result = $apiInstance->previewProductTypeChangeV1($storeId, $ecommerceV1ProductChangeProductTypeRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->previewProductTypeChangeV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1ProductChangeProductTypeRequest** | [**\Hostinger\Model\EcommerceV1ProductChangeProductTypeRequest**](../Model/EcommerceV1ProductChangeProductTypeRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductTypeChangePreviewResource**](../Model/EcommerceV1ProductProductTypeChangePreviewResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sortAllProductsV1()`

```php
sortAllProductsV1($storeId, $ecommerceV1ProductSortProductsRequest): \Hostinger\Model\EcommerceV1ProductProductsSortResource
```

Sort all products

Set how the store's All products list (the whole catalogue, not one category) is ordered: `sort` picks a sort (title, price, inventory, date added or bestsellers) or `custom` for the hand-arranged order, and `moves` place products right after another one. Choosing a sort keeps the hand-arranged order, so `custom` brings it back. `moves` act on the order currently shown (the sent `sort`, else the store's sort, else the hand-arranged order), save the result as the new hand-arranged order and switch the list to `custom`. Returns the sort now in effect.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1ProductSortProductsRequest = new \Hostinger\Model\EcommerceV1ProductSortProductsRequest(); // \Hostinger\Model\EcommerceV1ProductSortProductsRequest

try {
    $result = $apiInstance->sortAllProductsV1($storeId, $ecommerceV1ProductSortProductsRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->sortAllProductsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1ProductSortProductsRequest** | [**\Hostinger\Model\EcommerceV1ProductSortProductsRequest**](../Model/EcommerceV1ProductSortProductsRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductsSortResource**](../Model/EcommerceV1ProductProductsSortResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAProductV1()`

```php
updateAProductV1($storeId, $productId, $ecommerceV1ProductUpdateRequest): \Hostinger\Model\EcommerceV1ProductProductResponseResource
```

Update a product

Update a product's name, description, status, SEO settings or collections. Set status to published to make it buyable, draft to hide it, or archived to retire it. SEO settings (title, description, slug) left out keep their values. collection_changes adds or removes collections without touching the others. Variants, prices and inventory are managed through the variant endpoints, not here. Returns the updated product summary.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store that owns the product.
$productId = prod_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the product to update.
$ecommerceV1ProductUpdateRequest = new \Hostinger\Model\EcommerceV1ProductUpdateRequest(); // \Hostinger\Model\EcommerceV1ProductUpdateRequest

try {
    $result = $apiInstance->updateAProductV1($storeId, $productId, $ecommerceV1ProductUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->updateAProductV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store that owns the product. | |
| **productId** | **string**| The ID of the product to update. | |
| **ecommerceV1ProductUpdateRequest** | [**\Hostinger\Model\EcommerceV1ProductUpdateRequest**](../Model/EcommerceV1ProductUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductResponseResource**](../Model/EcommerceV1ProductProductResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadAndAttachAProductImageV1()`

```php
uploadAndAttachAProductImageV1($storeId, $productId, $ecommerceV1ProductUploadProductImageRequest): \Hostinger\Model\EcommerceV1ProductProductImageUploadResource
```

Upload and attach a product image

Fetch a raster image (JPEG, PNG, GIF or WebP, max 15MB) from a URL and attach it to a product in a single call. Image downloads require HTTPS on port 443 without embedded credentials. At most one redirect is allowed, and its destination must meet the same requirements. Private or reserved network destinations, unsupported URLs and longer redirect chains are rejected. The image is virus-scanned and validated by content, then stored on the CDN. Set is_thumbnail to make it the product's primary image.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceProductsApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store the product belongs to.
$productId = prod_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the product to attach the image to.
$ecommerceV1ProductUploadProductImageRequest = new \Hostinger\Model\EcommerceV1ProductUploadProductImageRequest(); // \Hostinger\Model\EcommerceV1ProductUploadProductImageRequest

try {
    $result = $apiInstance->uploadAndAttachAProductImageV1($storeId, $productId, $ecommerceV1ProductUploadProductImageRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceProductsApi->uploadAndAttachAProductImageV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store the product belongs to. | |
| **productId** | **string**| The ID of the product to attach the image to. | |
| **ecommerceV1ProductUploadProductImageRequest** | [**\Hostinger\Model\EcommerceV1ProductUploadProductImageRequest**](../Model/EcommerceV1ProductUploadProductImageRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1ProductProductImageUploadResource**](../Model/EcommerceV1ProductProductImageUploadResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
