# Hostinger\EcommerceWebhooksApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAnEcommerceWebhookV1()**](EcommerceWebhooksApi.md#createAnEcommerceWebhookV1) | **POST** /api/ecommerce/v1/stores/{store_id}/webhooks | Create an ecommerce webhook |
| [**deleteAnEcommerceWebhookV1()**](EcommerceWebhooksApi.md#deleteAnEcommerceWebhookV1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id} | Delete an ecommerce webhook |
| [**getAnEcommerceWebhookDeliveryV1()**](EcommerceWebhooksApi.md#getAnEcommerceWebhookDeliveryV1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/deliveries/{delivery_id} | Get an ecommerce webhook delivery |
| [**getAnEcommerceWebhookEventPayloadV1()**](EcommerceWebhooksApi.md#getAnEcommerceWebhookEventPayloadV1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/events/{event_id}/payload | Get an ecommerce webhook event payload |
| [**getAnEcommerceWebhookV1()**](EcommerceWebhooksApi.md#getAnEcommerceWebhookV1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id} | Get an ecommerce webhook |
| [**listEcommerceWebhookDeliveriesV1()**](EcommerceWebhooksApi.md#listEcommerceWebhookDeliveriesV1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/deliveries | List ecommerce webhook deliveries |
| [**listEcommerceWebhookSamplesV1()**](EcommerceWebhooksApi.md#listEcommerceWebhookSamplesV1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/samples | List ecommerce webhook samples |
| [**listEcommerceWebhooksV1()**](EcommerceWebhooksApi.md#listEcommerceWebhooksV1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks | List ecommerce webhooks |
| [**rotateAnEcommerceWebhookSecretV1()**](EcommerceWebhooksApi.md#rotateAnEcommerceWebhookSecretV1) | **POST** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/rotate-secret | Rotate an ecommerce webhook secret |
| [**sendATestEcommerceWebhookEventV1()**](EcommerceWebhooksApi.md#sendATestEcommerceWebhookEventV1) | **POST** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/test | Send a test ecommerce webhook event |
| [**updateAnEcommerceWebhookV1()**](EcommerceWebhooksApi.md#updateAnEcommerceWebhookV1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id} | Update an ecommerce webhook |


## `createAnEcommerceWebhookV1()`

```php
createAnEcommerceWebhookV1($storeId, $ecommerceV1WebhookStoreRequest): \Hostinger\Model\EcommerceV1WebhookWebhookCreationResource
```

Create an ecommerce webhook

Create an enabled subscription for your store to receive ecommerce events in external automation systems. Save the whsec_ signing secret securely; it is returned once. Up to ten endpoints, including disabled endpoints, may exist per store. Deliveries follow Standard Webhooks: verify the webhook-id, webhook-timestamp and webhook-signature headers against the raw body with an official Standard Webhooks library before parsing. Events can arrive out of order or more than once; deduplicate by event id.  400: the URL is not a public destination, or webhook_sales_channel_invalid (a channel ID does not belong to this store). 409 codes: webhook_endpoint_limit_reached, webhook_store_inactive, webhook_endpoint_catalog_busy (a catalog change is in progress; retry). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$ecommerceV1WebhookStoreRequest = new \Hostinger\Model\EcommerceV1WebhookStoreRequest(); // \Hostinger\Model\EcommerceV1WebhookStoreRequest

try {
    $result = $apiInstance->createAnEcommerceWebhookV1($storeId, $ecommerceV1WebhookStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->createAnEcommerceWebhookV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **ecommerceV1WebhookStoreRequest** | [**\Hostinger\Model\EcommerceV1WebhookStoreRequest**](../Model/EcommerceV1WebhookStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookCreationResource**](../Model/EcommerceV1WebhookWebhookCreationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAnEcommerceWebhookV1()`

```php
deleteAnEcommerceWebhookV1($storeId, $endpointId): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete an ecommerce webhook

Delete a subscription owned by your store, retaining delivery audit records.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$endpointId = whep_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Webhook endpoint ID belonging to this store.

try {
    $result = $apiInstance->deleteAnEcommerceWebhookV1($storeId, $endpointId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->deleteAnEcommerceWebhookV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **endpointId** | **string**| Webhook endpoint ID belonging to this store. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnEcommerceWebhookDeliveryV1()`

```php
getAnEcommerceWebhookDeliveryV1($storeId, $endpointId, $deliveryId): \Hostinger\Model\EcommerceV1WebhookWebhookDeliveryDetailResource
```

Get an ecommerce webhook delivery

Return one delivery with every attempt: receiver status code, duration, the first 2048 bytes of the response and the failure code. 404 webhook_delivery_not_found. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$endpointId = whep_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Webhook endpoint ID belonging to this store.
$deliveryId = whdel_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Delivery ID from the deliveries list.

try {
    $result = $apiInstance->getAnEcommerceWebhookDeliveryV1($storeId, $endpointId, $deliveryId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->getAnEcommerceWebhookDeliveryV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **endpointId** | **string**| Webhook endpoint ID belonging to this store. | |
| **deliveryId** | **string**| Delivery ID from the deliveries list. | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookDeliveryDetailResource**](../Model/EcommerceV1WebhookWebhookDeliveryDetailResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnEcommerceWebhookEventPayloadV1()`

```php
getAnEcommerceWebhookEventPayloadV1($storeId, $eventId): \Hostinger\Model\EcommerceV1WebhookWebhookEventPayloadResource
```

Get an ecommerce webhook event payload

Return the full event envelope captured when the event happened, byte for byte as stored. For a truncated delivery this is the full payload its pointer refers to. Never rebuilt from current product or order state. Payloads are kept for 30 days after the event; reading does not extend that. 404 webhook_event_not_found. 410 webhook_payload_expired: the 30-day retention has ended. 503 webhook_payload_unavailable: retry later. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$eventId = msg_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Event ID (`msg_` prefix): a delivery `event_id`, or `data.event_id` in a truncated delivery body.

try {
    $result = $apiInstance->getAnEcommerceWebhookEventPayloadV1($storeId, $eventId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->getAnEcommerceWebhookEventPayloadV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **eventId** | **string**| Event ID (&#x60;msg_&#x60; prefix): a delivery &#x60;event_id&#x60;, or &#x60;data.event_id&#x60; in a truncated delivery body. | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookEventPayloadResource**](../Model/EcommerceV1WebhookWebhookEventPayloadResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnEcommerceWebhookV1()`

```php
getAnEcommerceWebhookV1($storeId, $endpointId): \Hostinger\Model\EcommerceV1WebhookWebhookResource
```

Get an ecommerce webhook

Get a subscription owned by your store, without signing secrets.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$endpointId = whep_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Webhook endpoint ID belonging to this store.

try {
    $result = $apiInstance->getAnEcommerceWebhookV1($storeId, $endpointId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->getAnEcommerceWebhookV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **endpointId** | **string**| Webhook endpoint ID belonging to this store. | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookResource**](../Model/EcommerceV1WebhookWebhookResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEcommerceWebhookDeliveriesV1()`

```php
listEcommerceWebhookDeliveriesV1($storeId, $endpointId, $page): \Hostinger\Model\EcommerceListEcommerceWebhookDeliveriesV1200Response
```

List ecommerce webhook deliveries

List an endpoint's deliveries, newest first, with their status, attempt count, latest error and cancellation reason. Deliveries are not ordered by event time and may repeat an event for a retry. Use it to see whether a receiver got an event and why a delivery failed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$endpointId = whep_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Webhook endpoint ID belonging to this store.
$page = 1; // int | Page number

try {
    $result = $apiInstance->listEcommerceWebhookDeliveriesV1($storeId, $endpointId, $page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->listEcommerceWebhookDeliveriesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **endpointId** | **string**| Webhook endpoint ID belonging to this store. | |
| **page** | **int**| Page number | [optional] |

### Return type

[**\Hostinger\Model\EcommerceListEcommerceWebhookDeliveriesV1200Response**](../Model/EcommerceListEcommerceWebhookDeliveriesV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEcommerceWebhookSamplesV1()`

```php
listEcommerceWebhookSamplesV1($storeId, $type, $limit): \Hostinger\Model\EcommerceV1WebhookWebhookSampleListResource
```

List ecommerce webhook samples

Build example events of one type from the store's newest matching orders, fulfillments or products, shaped exactly like real deliveries, for setting up an integration. Orders match by state: `order.paid` by captured or refunded payment, `order.refunded` by refunded payment, `order.cancelled` by cancellation, `order.fulfilled` by fulfilled, shipped or returned fulfillment status; `fulfillment.cancelled` by cancelled fulfillments; `product.deleted` by deleted products, with only their ID. When nothing matches, returns one static example with this store's ID. Samples are unsigned and not stored: nothing is sent, no delivery history is added, and `data` is always complete.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$type = order.paid; // string | Catalog event type to sample.
$limit = 3; // int | Maximum samples to return (1-10, default 3). The static example is always a single sample.

try {
    $result = $apiInstance->listEcommerceWebhookSamplesV1($storeId, $type, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->listEcommerceWebhookSamplesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **type** | **string**| Catalog event type to sample. | |
| **limit** | **int**| Maximum samples to return (1-10, default 3). The static example is always a single sample. | [optional] |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookSampleListResource**](../Model/EcommerceV1WebhookWebhookSampleListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEcommerceWebhooksV1()`

```php
listEcommerceWebhooksV1($storeId): \Hostinger\Model\EcommerceV1WebhookWebhookListResource
```

List ecommerce webhooks

List your store's subscriptions for external automation systems, without signing secrets.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.

try {
    $result = $apiInstance->listEcommerceWebhooksV1($storeId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->listEcommerceWebhooksV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookListResource**](../Model/EcommerceV1WebhookWebhookListResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `rotateAnEcommerceWebhookSecretV1()`

```php
rotateAnEcommerceWebhookSecretV1($storeId, $endpointId): \Hostinger\Model\EcommerceV1WebhookWebhookSecretResource
```

Rotate an ecommerce webhook secret

Explicitly rotate the signing secret of an enabled endpoint on an active store. Save the new secret securely. Prior secrets retain their original 24-hour overlap deadlines. Repeated calls create distinct secrets, up to five live secrets. Wait for an old secret to expire at the limit. After a lost response, explicitly rotate again; stored secrets cannot be retrieved. No daily renewal is required.  409 codes: webhook_endpoint_disabled (endpoint is disabled or revoked), webhook_store_inactive, webhook_secret_rotation_limit_reached (five live secrets). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$endpointId = whep_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Webhook endpoint ID belonging to this store.

try {
    $result = $apiInstance->rotateAnEcommerceWebhookSecretV1($storeId, $endpointId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->rotateAnEcommerceWebhookSecretV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **endpointId** | **string**| Webhook endpoint ID belonging to this store. | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookSecretResource**](../Model/EcommerceV1WebhookWebhookSecretResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendATestEcommerceWebhookEventV1()`

```php
sendATestEcommerceWebhookEventV1($storeId, $endpointId, $ecommerceV1WebhookSendTestRequest): \Hostinger\Model\EcommerceV1WebhookWebhookTestResource
```

Send a test ecommerce webhook event

Send one signed test event with static example content to the endpoint's saved URL and return the receiver's answer with the exact payload sent. This is a real HTTP request that can trigger the receiver's automation. Signed like real deliveries, with every live signing secret. Disabled endpoints can be tested; testing never enables an endpoint, changes its health, retries, or adds delivery history. A receiver failure or timeout is reported in `test.error` with status 200. 409 codes: webhook_endpoint_revoked, webhook_store_inactive. 429 webhook_test_rate_limited: ten tests per endpoint per minute; retry after `Retry-After` seconds. 503 webhook_test_unavailable: retry later. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$endpointId = whep_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Webhook endpoint ID belonging to this store.
$ecommerceV1WebhookSendTestRequest = new \Hostinger\Model\EcommerceV1WebhookSendTestRequest(); // \Hostinger\Model\EcommerceV1WebhookSendTestRequest

try {
    $result = $apiInstance->sendATestEcommerceWebhookEventV1($storeId, $endpointId, $ecommerceV1WebhookSendTestRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->sendATestEcommerceWebhookEventV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **endpointId** | **string**| Webhook endpoint ID belonging to this store. | |
| **ecommerceV1WebhookSendTestRequest** | [**\Hostinger\Model\EcommerceV1WebhookSendTestRequest**](../Model/EcommerceV1WebhookSendTestRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookTestResource**](../Model/EcommerceV1WebhookWebhookTestResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAnEcommerceWebhookV1()`

```php
updateAnEcommerceWebhookV1($storeId, $endpointId, $ecommerceV1WebhookUpdateRequest): \Hostinger\Model\EcommerceV1WebhookWebhookResource
```

Update an ecommerce webhook

Change the receiver, events, channel filter or enabled state. Omitted fields are preserved; a null channel filter restores store-wide delivery. Endpoints disabled automatically after a 410 Gone (receiver_gone) or persistent delivery failures (receiver_failing) resume with enabled: true; events from the disabled period are not sent. Lifecycle-revoked endpoints cannot be enabled again: delete them and create fresh subscriptions after recovery.  400 codes: webhook_destination_not_allowed (the new URL, or the saved URL when enabling, is not a public destination), webhook_sales_channel_invalid. 409 codes: webhook_endpoint_revoked, webhook_store_inactive, webhook_endpoint_catalog_busy (retry). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\EcommerceWebhooksApi(config: $config);
$storeId = store_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | ID of the store owned by your account.
$endpointId = whep_01J8Z5F8W9K8M4A7B3C2D1E0FG; // string | Webhook endpoint ID belonging to this store.
$ecommerceV1WebhookUpdateRequest = new \Hostinger\Model\EcommerceV1WebhookUpdateRequest(); // \Hostinger\Model\EcommerceV1WebhookUpdateRequest

try {
    $result = $apiInstance->updateAnEcommerceWebhookV1($storeId, $endpointId, $ecommerceV1WebhookUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EcommerceWebhooksApi->updateAnEcommerceWebhookV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **storeId** | **string**| ID of the store owned by your account. | |
| **endpointId** | **string**| Webhook endpoint ID belonging to this store. | |
| **ecommerceV1WebhookUpdateRequest** | [**\Hostinger\Model\EcommerceV1WebhookUpdateRequest**](../Model/EcommerceV1WebhookUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\EcommerceV1WebhookWebhookResource**](../Model/EcommerceV1WebhookWebhookResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
