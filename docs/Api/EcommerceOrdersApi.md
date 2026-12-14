# Hostinger\EcommerceOrdersApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelAnOrderV1()**](EcommerceOrdersApi.md#cancelAnOrderV1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/cancel | Cancel an order |
| [**createOrderDownloadsLinkV1()**](EcommerceOrdersApi.md#createOrderDownloadsLinkV1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/downloads-link | Create order downloads link |
| [**emailInvoiceArchiveV1()**](EcommerceOrdersApi.md#emailInvoiceArchiveV1) | **POST** /api/ecommerce/v1/stores/{store_id}/invoices/exports | Email invoice archive |
| [**fulfilAnOrderV1()**](EcommerceOrdersApi.md#fulfilAnOrderV1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/fulfill | Fulfil an order |
| [**listOrderInvoicesV1()**](EcommerceOrdersApi.md#listOrderInvoicesV1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/invoices | List order invoices |
| [**listStoreOrdersV1()**](EcommerceOrdersApi.md#listStoreOrdersV1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders | List store orders |
| [**markAnOrderAsRefundedV1()**](EcommerceOrdersApi.md#markAnOrderAsRefundedV1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/mark-refunded | Mark an order as refunded |
| [**resendOrderDigitalProductsEmailV1()**](EcommerceOrdersApi.md#resendOrderDigitalProductsEmailV1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/digital-email/resend | Resend order digital products email |
| [**retrieveAnOrderV1()**](EcommerceOrdersApi.md#retrieveAnOrderV1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders/{order_id} | Retrieve an order |
| [**updateOrderTrackingV1()**](EcommerceOrdersApi.md#updateOrderTrackingV1) | **PUT** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/tracking | Update order tracking |


## `cancelAnOrderV1()`

```php
cancelAnOrderV1($storeId, $orderId, $ecommerceV1OrderCancelRequest): \Hostinger\Model\EcommerceV1OrderOrderResponseResource
```

Cancel an order

Cancel the order and optionally email the customer. Returns the updated order summary.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store that owns the order.
$orderId = order_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the order to cancel.
$ecommerceV1OrderCancelRequest = new \Hostinger\Model\EcommerceV1OrderCancelRequest(); // \Hostinger\Model\EcommerceV1OrderCancelRequest

try {
    $result = $apiInstance->cancelAnOrderV1($storeId, $orderId, $ecommerceV1OrderCancelRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->cancelAnOrderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store that owns the order. | |
| **orderId** | **string**| The ID of the order to cancel. | |
| **ecommerceV1OrderCancelRequest** | [**\Hostinger\Model\EcommerceV1OrderCancelRequest**](../Model/EcommerceV1OrderCancelRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderResponseResource**](../Model/EcommerceV1OrderOrderResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createOrderDownloadsLinkV1()`

```php
createOrderDownloadsLinkV1($storeId, $orderId): \Hostinger\Model\EcommerceV1OrderOrderDownloadsLinkResponseResource
```

Create order downloads link

Return a link to the buyer's download page for one order with digital products, to see what the buyer sees or to paste into a reply to them. Sends nothing. The page shows the order's real state: its files when paid, otherwise that it is not paid, refunded or canceled. Each file's download period counts from when this link is created. The link works for one year and anyone with it can download the files. 409 order_digital_items_missing: the order has no digital products. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$orderId = order_01K4A6J01SV40DT2NJM1H4CEV8; // string | Order ID from the orders list.

try {
    $result = $apiInstance->createOrderDownloadsLinkV1($storeId, $orderId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->createOrderDownloadsLinkV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **orderId** | **string**| Order ID from the orders list. | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderDownloadsLinkResponseResource**](../Model/EcommerceV1OrderOrderDownloadsLinkResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `emailInvoiceArchiveV1()`

```php
emailInvoiceArchiveV1($storeId, $ecommerceV1InvoiceExportRequest): \Hostinger\Model\EcommerceV1InvoiceInvoiceExportResource
```

Email invoice archive

Email the store owner a link to a ZIP of the invoices the store issued from `from` to `to` (inclusive days): the stored PDFs, cancellation documents included, and a CSV register with each invoice's buyer and net, tax and gross per tax rate. Returns at once; the emailed link works for 48 hours. It does not return the archive or the link and emails no one but the owner. A range spans at most 366 days and 10000 invoices. 400 codes: invoice_archive_range_too_long, invoice_archive_no_documents, invoice_archive_too_many_documents. 409 invoice_archive_no_owner_email. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1InvoiceExportRequest = new \Hostinger\Model\EcommerceV1InvoiceExportRequest(); // \Hostinger\Model\EcommerceV1InvoiceExportRequest

try {
    $result = $apiInstance->emailInvoiceArchiveV1($storeId, $ecommerceV1InvoiceExportRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->emailInvoiceArchiveV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1InvoiceExportRequest** | [**\Hostinger\Model\EcommerceV1InvoiceExportRequest**](../Model/EcommerceV1InvoiceExportRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1InvoiceInvoiceExportResource**](../Model/EcommerceV1InvoiceInvoiceExportResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fulfilAnOrderV1()`

```php
fulfilAnOrderV1($storeId, $orderId, $ecommerceV1OrderFulfillRequest): \Hostinger\Model\EcommerceV1OrderOrderResponseResource
```

Fulfil an order

Create a fulfilment for the order and attach tracking in one call. Omit items to fulfil every remaining unfulfilled item. Returns the updated order summary.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store that owns the order.
$orderId = order_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the order to fulfil.
$ecommerceV1OrderFulfillRequest = new \Hostinger\Model\EcommerceV1OrderFulfillRequest(); // \Hostinger\Model\EcommerceV1OrderFulfillRequest

try {
    $result = $apiInstance->fulfilAnOrderV1($storeId, $orderId, $ecommerceV1OrderFulfillRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->fulfilAnOrderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store that owns the order. | |
| **orderId** | **string**| The ID of the order to fulfil. | |
| **ecommerceV1OrderFulfillRequest** | [**\Hostinger\Model\EcommerceV1OrderFulfillRequest**](../Model/EcommerceV1OrderFulfillRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderResponseResource**](../Model/EcommerceV1OrderOrderResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listOrderInvoicesV1()`

```php
listOrderInvoicesV1($storeId, $orderId): \Hostinger\Model\EcommerceV1OrderOrderInvoiceListResource
```

List order invoices

List the invoices issued for an order, oldest first, with each one's number, type, issue date and cancellation date. An empty list means the order has no invoice yet. Returns no PDF and issues, cancels or sends nothing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$orderId = order_01K4A6J01SV40DT2NJM1H4CEV8; // string | Order ID from the orders list.

try {
    $result = $apiInstance->listOrderInvoicesV1($storeId, $orderId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->listOrderInvoicesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **orderId** | **string**| Order ID from the orders list. | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderInvoiceListResource**](../Model/EcommerceV1OrderOrderInvoiceListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listStoreOrdersV1()`

```php
listStoreOrdersV1($storeId, $status, $paymentStatus, $fulfillmentStatus, $email, $displayId, $q, $createdAtFrom, $createdAtTo, $page): \Hostinger\Model\EcommerceListStoreOrdersV1200Response
```

List store orders

List a store's orders newest first as summaries. Filter by status, payment or fulfilment status, customer email, order number or a free-text query. Amounts are in the smallest currency unit. Retrieve a single order for its line items, addresses and fulfilments.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store to list orders for.
$status = array('status_example'); // string[] | Order statuses to include.
$paymentStatus = array('paymentStatus_example'); // string[] | Payment statuses to include. A paid order is \"captured\".
$fulfillmentStatus = array('fulfillmentStatus_example'); // string[] | Fulfilment statuses to include.
$email = buyer@example.com; // string | Customer email, matched exactly.
$displayId = 1042; // string | The order number the merchant and customer see.
$q = blue shirt; // string | Free-text search over customer name, email, order number and line items.
$createdAtFrom = 2026-01-01; // string | Earliest creation time to include, inclusive. Accepts a date or ISO date-time (UTC).
$createdAtTo = 2026-01-31; // string | Latest creation time to include, inclusive. A bare date covers that whole day.
$page = 1; // int | Page number

try {
    $result = $apiInstance->listStoreOrdersV1($storeId, $status, $paymentStatus, $fulfillmentStatus, $email, $displayId, $q, $createdAtFrom, $createdAtTo, $page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->listStoreOrdersV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store to list orders for. | |
| **status** | [**string[]**](../Model/string.md)| Order statuses to include. | [optional] |
| **paymentStatus** | [**string[]**](../Model/string.md)| Payment statuses to include. A paid order is \&quot;captured\&quot;. | [optional] |
| **fulfillmentStatus** | [**string[]**](../Model/string.md)| Fulfilment statuses to include. | [optional] |
| **email** | **string**| Customer email, matched exactly. | [optional] |
| **displayId** | **string**| The order number the merchant and customer see. | [optional] |
| **q** | **string**| Free-text search over customer name, email, order number and line items. | [optional] |
| **createdAtFrom** | **string**| Earliest creation time to include, inclusive. Accepts a date or ISO date-time (UTC). | [optional] |
| **createdAtTo** | **string**| Latest creation time to include, inclusive. A bare date covers that whole day. | [optional] |
| **page** | **int**| Page number | [optional] |

### Return type

[**\Hostinger\Model\EcommerceListStoreOrdersV1200Response**](../Model/EcommerceListStoreOrdersV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markAnOrderAsRefundedV1()`

```php
markAnOrderAsRefundedV1($storeId, $orderId, $ecommerceV1OrderMarkRefundedRequest): \Hostinger\Model\EcommerceV1OrderOrderResponseResource
```

Mark an order as refunded

Record a refund the store owner already made outside the store. No money moves and no email is sent. Only open manual-payment orders flagged with `metadata.manual_refund_required` and not already refunded are eligible (otherwise 409). Omitting `amount` refunds the remaining balance, or marks the order refunded if the balance is zero; on a mixed order with cancelled appointments and active lines, an appointment-cancellation flag refunds the cancelled totals less prior refunds, and any other flag leaves the order unchanged. A full refund restores stock, discounts and gift card usage. An amount above the refundable balance returns 400. Returns the order summary. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$orderId = order_01K4A6J01SV40DT2NJM1H4CEV8; // string | Order ID from the orders list.
$ecommerceV1OrderMarkRefundedRequest = new \Hostinger\Model\EcommerceV1OrderMarkRefundedRequest(); // \Hostinger\Model\EcommerceV1OrderMarkRefundedRequest

try {
    $result = $apiInstance->markAnOrderAsRefundedV1($storeId, $orderId, $ecommerceV1OrderMarkRefundedRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->markAnOrderAsRefundedV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **orderId** | **string**| Order ID from the orders list. | |
| **ecommerceV1OrderMarkRefundedRequest** | [**\Hostinger\Model\EcommerceV1OrderMarkRefundedRequest**](../Model/EcommerceV1OrderMarkRefundedRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderResponseResource**](../Model/EcommerceV1OrderOrderResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resendOrderDigitalProductsEmailV1()`

```php
resendOrderDigitalProductsEmailV1($storeId, $orderId): \Hostinger\Model\EcommerceV1OrderOrderDigitalEmailResponseResource
```

Resend order digital products email

Email the customer of one paid order the download links of its digital products again, with fresh links, to the address on the order and in the language they checked out in. Sends only the digital products email, never the order confirmation, and cannot send to another address. An email cannot be unsent. 409 codes: order_email_missing, order_digital_items_missing, order_not_paid (unpaid, refunded or canceled). 429 order_digital_email_resend_rate_limited: at most 5 resends per order in 10 minutes; wait instead of retrying. Returns the address the email was sent to. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$orderId = order_01K4A6J01SV40DT2NJM1H4CEV8; // string | Order ID from the orders list.

try {
    $result = $apiInstance->resendOrderDigitalProductsEmailV1($storeId, $orderId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->resendOrderDigitalProductsEmailV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **orderId** | **string**| Order ID from the orders list. | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderDigitalEmailResponseResource**](../Model/EcommerceV1OrderOrderDigitalEmailResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `retrieveAnOrderV1()`

```php
retrieveAnOrderV1($storeId, $orderId): \Hostinger\Model\EcommerceV1OrderOrderDetailResponseResource
```

Retrieve an order

Retrieve one order in full: line items (each with the id the fulfil endpoint needs), addresses, the totals breakdown and fulfilments with tracking. Amounts are in the smallest currency unit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the store that owns the order.
$orderId = order_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | The ID of the order to retrieve.

try {
    $result = $apiInstance->retrieveAnOrderV1($storeId, $orderId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->retrieveAnOrderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| The ID of the store that owns the order. | |
| **orderId** | **string**| The ID of the order to retrieve. | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderDetailResponseResource**](../Model/EcommerceV1OrderOrderDetailResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateOrderTrackingV1()`

```php
updateOrderTrackingV1($storeId, $orderId, $ecommerceV1OrderUpdateTrackingRequest): \Hostinger\Model\EcommerceV1OrderOrderDetailResponseResource
```

Update order tracking

Replace the tracking numbers and URLs of one fulfilment of an order. Use it to add or correct tracking after fulfilment instead of cancelling and fulfilling again, which emails the customer a second shipping confirmation. `tracking` is the complete list: numbers left out are removed. The customer is emailed the new tracking unless `notify_customer` is false. Omit `fulfillment_id` unless the order has several fulfilments that are not canceled (otherwise 409); take the ID from the order detail `fulfillments`. Tracking that TikTok Shop, Shiprocket, Printful or a bought shipping label supplies cannot be edited (409). Returns the updated order detail. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceOrdersApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$orderId = order_01K4A6J01SV40DT2NJM1H4CEV8; // string | Order ID from the orders list.
$ecommerceV1OrderUpdateTrackingRequest = new \Hostinger\Model\EcommerceV1OrderUpdateTrackingRequest(); // \Hostinger\Model\EcommerceV1OrderUpdateTrackingRequest

try {
    $result = $apiInstance->updateOrderTrackingV1($storeId, $orderId, $ecommerceV1OrderUpdateTrackingRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceOrdersApi->updateOrderTrackingV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **orderId** | **string**| Order ID from the orders list. | |
| **ecommerceV1OrderUpdateTrackingRequest** | [**\Hostinger\Model\EcommerceV1OrderUpdateTrackingRequest**](../Model/EcommerceV1OrderUpdateTrackingRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1OrderOrderDetailResponseResource**](../Model/EcommerceV1OrderOrderDetailResponseResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
