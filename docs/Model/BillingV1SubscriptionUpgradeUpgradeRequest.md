# # BillingV1SubscriptionUpgradeUpgradeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**itemPriceId** | **string** | Price item ID of the target plan, one of the subscription&#39;s &#x60;upgrade_prices&#x60; |
**quantity** | **int** | Quantity of the target plan. Defaults to 1; it cannot be lower than the current quantity |
**paymentMethodId** | **int** | Payment method ID, default will be used if not provided |
**coupons** | **mixed[]** | Discount coupon codes. At most one, and it must be valid for upgrades |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
