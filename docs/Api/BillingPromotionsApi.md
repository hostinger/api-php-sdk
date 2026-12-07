# Hostinger\BillingPromotionsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**claimPromotionV1()**](BillingPromotionsApi.md#claimPromotionV1) | **POST** /api/billing/v1/promotions/{promotionCode}/claim | Claim promotion |
| [**getClaimablePromotionListV1()**](BillingPromotionsApi.md#getClaimablePromotionListV1) | **GET** /api/billing/v1/promotions | Get claimable promotion list |


## `claimPromotionV1()`

```php
claimPromotionV1($promotionCode): \Hostinger\Model\BillingV1SubscriptionTrialSubscriptionResource
```

Claim promotion

Claims a promotion for the current account and creates a trial subscription. This creates a real subscription; confirm with the user before calling.  Use a `code` from the [claimable promotion list endpoint](#tag/billing-promotions). An invalid, expired or fully redeemed code, or one this account has already claimed as many times as the promotion allows, is rejected with `422`.  The response is the new trial subscription; `trial_ends_at` is when the trial ends. It then also appears in the [subscription list endpoint](#tag/billing-subscriptions).  Use this endpoint to start a free trial from a promotion.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingPromotionsApi(config: $config);
$promotionCode = K9OTUCBMLWEE; // string | Promotion code, the `code` of a promotion from the claimable promotion list

try {
    $result = $apiInstance->claimPromotionV1($promotionCode);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingPromotionsApi->claimPromotionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **promotionCode** | **string**| Promotion code, the &#x60;code&#x60; of a promotion from the claimable promotion list | |

### Return type

[**\Hostinger\Model\BillingV1SubscriptionTrialSubscriptionResource**](../Model/BillingV1SubscriptionTrialSubscriptionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClaimablePromotionListV1()`

```php
getClaimablePromotionListV1(): \Hostinger\Model\BillingV1PromotionPromotionResource[]
```

Get claimable promotion list

Returns trial promotions the current account can claim right now. Use the `code` with the [claim promotion endpoint](#tag/billing-promotions).  Returns at most 20 promotions, newest first. Each call checks a limited number of promotions, so the list can be incomplete, or empty while claimable promotions exist.  Use this endpoint to find free trials available to your account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\BillingPromotionsApi(config: $config);

try {
    $result = $apiInstance->getClaimablePromotionListV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingPromotionsApi->getClaimablePromotionListV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\BillingV1PromotionPromotionResource[]**](../Model/BillingV1PromotionPromotionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
