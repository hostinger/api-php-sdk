# Hostinger\BillingSubscriptionsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**disableAutoRenewalV1()**](BillingSubscriptionsApi.md#disableAutoRenewalV1) | **DELETE** /api/billing/v1/subscriptions/{subscriptionId}/auto-renewal/disable | Disable auto-renewal |
| [**enableAutoRenewalV1()**](BillingSubscriptionsApi.md#enableAutoRenewalV1) | **PATCH** /api/billing/v1/subscriptions/{subscriptionId}/auto-renewal/enable | Enable auto-renewal |
| [**estimateSubscriptionUpgradeV1()**](BillingSubscriptionsApi.md#estimateSubscriptionUpgradeV1) | **POST** /api/billing/v1/subscriptions/{subscriptionId}/upgrade/estimate | Estimate subscription upgrade |
| [**getSubscriptionListV1()**](BillingSubscriptionsApi.md#getSubscriptionListV1) | **GET** /api/billing/v1/subscriptions | Get subscription list |
| [**renewSubscriptionV1()**](BillingSubscriptionsApi.md#renewSubscriptionV1) | **POST** /api/billing/v1/subscriptions/{subscriptionId}/renew | Renew subscription |
| [**upgradeSubscriptionV1()**](BillingSubscriptionsApi.md#upgradeSubscriptionV1) | **POST** /api/billing/v1/subscriptions/{subscriptionId}/upgrade | Upgrade subscription |


## `disableAutoRenewalV1()`

```php
disableAutoRenewalV1($subscriptionId): \Hostinger\Model\BillingV1SubscriptionSubscriptionResource
```

Disable auto-renewal

Disable auto-renewal for a subscription.  Use this endpoint when disable auto-renewal for a subscription.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingSubscriptionsApi(config: $config);
$subscriptionId = Cxy353Uhl1xC54pG6; // string | Subscription ID

try {
    $result = $apiInstance->disableAutoRenewalV1($subscriptionId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingSubscriptionsApi->disableAutoRenewalV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **subscriptionId** | **string**| Subscription ID | |

### Return type

[**\Hostinger\Model\BillingV1SubscriptionSubscriptionResource**](../Model/BillingV1SubscriptionSubscriptionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableAutoRenewalV1()`

```php
enableAutoRenewalV1($subscriptionId): \Hostinger\Model\BillingV1SubscriptionSubscriptionResource
```

Enable auto-renewal

Enable auto-renewal for a subscription.  Use this endpoint when enable auto-renewal for a subscription.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingSubscriptionsApi(config: $config);
$subscriptionId = Cxy353Uhl1xC54pG6; // string | Subscription ID

try {
    $result = $apiInstance->enableAutoRenewalV1($subscriptionId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingSubscriptionsApi->enableAutoRenewalV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **subscriptionId** | **string**| Subscription ID | |

### Return type

[**\Hostinger\Model\BillingV1SubscriptionSubscriptionResource**](../Model/BillingV1SubscriptionSubscriptionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `estimateSubscriptionUpgradeV1()`

```php
estimateSubscriptionUpgradeV1($subscriptionId, $billingV1SubscriptionUpgradeEstimateRequest): \Hostinger\Model\BillingV1SubscriptionUpgradeUpgradeEstimateResource
```

Estimate subscription upgrade

Estimate the price of upgrading a subscription to another plan.  Use an `item_price_id` from the subscription's `upgrade_prices` in the [subscription list endpoint](#tag/billing-subscriptions). The estimate includes discounts, the coupon and tax. The credit for the unused time of the current plan is in `credits_applied` for most plans and in `discount` for others; `amount_due` already accounts for it and is what the [upgrade endpoint](#tag/billing-subscriptions) charges for the same request.  The estimate uses the plan's standard upgrade price. Personal offers shown in hPanel do not apply to upgrades made through the API.  A target plan outside `upgrade_prices`, a cancelled subscription, one with unpaid invoices, or an invalid coupon is rejected with `422`.  Use this endpoint to show the customer the price before upgrading.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingSubscriptionsApi(config: $config);
$subscriptionId = Cxy353Uhl1xC54pG6; // string | Subscription ID
$billingV1SubscriptionUpgradeEstimateRequest = new \Hostinger\Model\BillingV1SubscriptionUpgradeEstimateRequest(); // \Hostinger\Model\BillingV1SubscriptionUpgradeEstimateRequest

try {
    $result = $apiInstance->estimateSubscriptionUpgradeV1($subscriptionId, $billingV1SubscriptionUpgradeEstimateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingSubscriptionsApi->estimateSubscriptionUpgradeV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **subscriptionId** | **string**| Subscription ID | |
| **billingV1SubscriptionUpgradeEstimateRequest** | [**\Hostinger\Model\BillingV1SubscriptionUpgradeEstimateRequest**](../Model/BillingV1SubscriptionUpgradeEstimateRequest.md)|  | |

### Return type

[**\Hostinger\Model\BillingV1SubscriptionUpgradeUpgradeEstimateResource**](../Model/BillingV1SubscriptionUpgradeUpgradeEstimateResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSubscriptionListV1()`

```php
getSubscriptionListV1(): \Hostinger\Model\BillingV1SubscriptionSubscriptionResource[]
```

Get subscription list

Retrieve a list of all subscriptions associated with your account.  Use this endpoint to monitor active services and billing status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingSubscriptionsApi(config: $config);

try {
    $result = $apiInstance->getSubscriptionListV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingSubscriptionsApi->getSubscriptionListV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\BillingV1SubscriptionSubscriptionResource[]**](../Model/BillingV1SubscriptionSubscriptionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renewSubscriptionV1()`

```php
renewSubscriptionV1($subscriptionId, $billingV1SubscriptionRenewalRenewRequest): \Hostinger\Model\BillingV1OrderOrderResource
```

Renew subscription

Create a renewal order for an existing Hostinger subscription.  This endpoint places a renewal order for a single subscription, leveraging the existing billing infrastructure. Use the [subscriptions endpoint](#tag/billing-subscriptions) to look up the `subscriptionId` values available for renewal.  If no payment method is provided, your default payment method will be used automatically.  If the response is `202 Accepted`, the payment is still being processed and the renewal will complete asynchronously once the payment is confirmed.  Use this endpoint to renew any subscription available in your account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingSubscriptionsApi(config: $config);
$subscriptionId = Cxy353Uhl1xC54pG6; // string | Subscription ID
$billingV1SubscriptionRenewalRenewRequest = new \Hostinger\Model\BillingV1SubscriptionRenewalRenewRequest(); // \Hostinger\Model\BillingV1SubscriptionRenewalRenewRequest

try {
    $result = $apiInstance->renewSubscriptionV1($subscriptionId, $billingV1SubscriptionRenewalRenewRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingSubscriptionsApi->renewSubscriptionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **subscriptionId** | **string**| Subscription ID | |
| **billingV1SubscriptionRenewalRenewRequest** | [**\Hostinger\Model\BillingV1SubscriptionRenewalRenewRequest**](../Model/BillingV1SubscriptionRenewalRenewRequest.md)|  | [optional] |

### Return type

[**\Hostinger\Model\BillingV1OrderOrderResource**](../Model/BillingV1OrderOrderResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upgradeSubscriptionV1()`

```php
upgradeSubscriptionV1($subscriptionId, $billingV1SubscriptionUpgradeUpgradeRequest): \Hostinger\Model\BillingV1OrderOrderResource
```

Upgrade subscription

Upgrade a subscription to another plan and charge the difference. This places a real order and charges the payment method. First call the [upgrade estimate endpoint](#tag/billing-subscriptions) with the same request, show the customer its `amount_due`, and get their confirmation before calling.  Use an `item_price_id` from the subscription's `upgrade_prices` in the [subscription list endpoint](#tag/billing-subscriptions).  If no payment method is provided, your default payment method will be used automatically.  The order uses the plan's standard upgrade price. Personal offers shown in hPanel do not apply to upgrades made through the API.  A target plan outside `upgrade_prices`, a cancelled subscription, one with unpaid invoices, or an invalid coupon is rejected with `422`.  If the response is `202 Accepted`, the payment is still being processed and the upgrade will complete asynchronously once the payment is confirmed.  Use this endpoint to move a subscription to a higher plan.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingSubscriptionsApi(config: $config);
$subscriptionId = Cxy353Uhl1xC54pG6; // string | Subscription ID
$billingV1SubscriptionUpgradeUpgradeRequest = new \Hostinger\Model\BillingV1SubscriptionUpgradeUpgradeRequest(); // \Hostinger\Model\BillingV1SubscriptionUpgradeUpgradeRequest

try {
    $result = $apiInstance->upgradeSubscriptionV1($subscriptionId, $billingV1SubscriptionUpgradeUpgradeRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingSubscriptionsApi->upgradeSubscriptionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **subscriptionId** | **string**| Subscription ID | |
| **billingV1SubscriptionUpgradeUpgradeRequest** | [**\Hostinger\Model\BillingV1SubscriptionUpgradeUpgradeRequest**](../Model/BillingV1SubscriptionUpgradeUpgradeRequest.md)|  | |

### Return type

[**\Hostinger\Model\BillingV1OrderOrderResource**](../Model/BillingV1OrderOrderResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
