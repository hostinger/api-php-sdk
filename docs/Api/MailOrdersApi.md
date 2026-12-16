# Hostinger\MailOrdersApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getOrderPlanV1()**](MailOrdersApi.md#getOrderPlanV1) | **GET** /api/mail/v1/orders/{orderId}/plan | Get order plan |
| [**listOrdersV1()**](MailOrdersApi.md#listOrdersV1) | **GET** /api/mail/v1/orders | List orders |
| [**setUpOrderDomainV1()**](MailOrdersApi.md#setUpOrderDomainV1) | **POST** /api/mail/v1/orders/{orderId}/setup | Set up order domain |


## `getOrderPlanV1()`

```php
getOrderPlanV1($orderId): \Hostinger\Model\MailV1OrdersPlanResource
```

Get order plan

Retrieve the plan the given mail order was purchased with, including domain-level and mailbox-level quotas, limits, and protocol availability.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\MailOrdersApi(config: $config);
$orderId = OR1a2b3c4d5e6f7g; // string | Order resource ID

try {
    $result = $apiInstance->getOrderPlanV1($orderId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MailOrdersApi->getOrderPlanV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**| Order resource ID | |

### Return type

[**\Hostinger\Model\MailV1OrdersPlanResource**](../Model/MailV1OrdersPlanResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listOrdersV1()`

```php
listOrdersV1($domain, $status, $isTrial, $sort, $page, $perPage): \Hostinger\Model\MailListOrdersV1200Response
```

List orders

Retrieve a paginated list of mail orders associated with your account.  Use this endpoint to monitor your mail services, including their status, plan, attached domain, and expiration details.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\MailOrdersApi(config: $config);
$domain = example.com; // string | Filter orders by domain name (exact match)
$status = active; // string | Filter orders by status
$isTrial = false; // bool | Filter orders by trial state
$sort = -created_at; // string | Sort orders by field. Prefix with `-` for descending order.
$page = 1; // int | Page number
$perPage = 25; // int | Number of items per page

try {
    $result = $apiInstance->listOrdersV1($domain, $status, $isTrial, $sort, $page, $perPage);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MailOrdersApi->listOrdersV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Filter orders by domain name (exact match) | [optional] |
| **status** | **string**| Filter orders by status | [optional] |
| **isTrial** | **bool**| Filter orders by trial state | [optional] |
| **sort** | **string**| Sort orders by field. Prefix with &#x60;-&#x60; for descending order. | [optional] [default to &#39;-created_at&#39;] |
| **page** | **int**| Page number | [optional] |
| **perPage** | **int**| Number of items per page | [optional] [default to 25] |

### Return type

[**\Hostinger\Model\MailListOrdersV1200Response**](../Model/MailListOrdersV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setUpOrderDomainV1()`

```php
setUpOrderDomainV1($orderId, $mailV1SchemaSetupOrderRequestSchema): \Hostinger\Model\CommonSuccessEmptyResource
```

Set up order domain

Attach a domain to a mail order that is waiting for setup, which activates the order. A mail plan bought through the billing endpoints starts in the `pending_setup` status without a domain, and mailboxes cannot be created until this step is done.  Find the order with the list orders endpoint (`GET /api/mail/v1/orders`) filtered by `status=pending_setup`; a newly purchased order can take a short while to appear. Once this call succeeds the order is `active` and mailboxes can be created with the create mailbox endpoint (`POST /api/mail/v1/orders/{orderId}/mailboxes`). The domain of an order cannot be changed through the API afterwards, so confirm the order and the domain with the user before calling this endpoint.  The domain must be in your Hostinger account or have its ownership proven. A domain that is neither returns 422 with `ERR_DOMAIN_PENDING_VERIFICATION`: use the verify domain ownership endpoint (`POST /api/mail/v1/domains/verify-ownership`) to get the DNS records to add, then retry once the domain is verified.  Returns 404 when the order does not exist or is not accessible to you, and 409 when the order already has a domain (`ERR_ORDER_SETUP_ALREADY_COMPLETED`) or the domain is already used by another active email service (`ERR_ORDER_EXISTS`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\MailOrdersApi(config: $config);
$orderId = OR1a2b3c4d5e6f7g; // string | Order resource ID
$mailV1SchemaSetupOrderRequestSchema = new \Hostinger\Model\MailV1SchemaSetupOrderRequestSchema(); // \Hostinger\Model\MailV1SchemaSetupOrderRequestSchema

try {
    $result = $apiInstance->setUpOrderDomainV1($orderId, $mailV1SchemaSetupOrderRequestSchema);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MailOrdersApi->setUpOrderDomainV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**| Order resource ID | |
| **mailV1SchemaSetupOrderRequestSchema** | [**\Hostinger\Model\MailV1SchemaSetupOrderRequestSchema**](../Model/MailV1SchemaSetupOrderRequestSchema.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
