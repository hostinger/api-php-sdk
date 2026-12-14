# # BillingV1SubscriptionUpgradeUpgradeEstimateResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **string** | Currency code |
**subtotal** | **int** | Price of the target plan (exc. VAT), in cents |
**discount** | **int** | Discounts, in cents: the upgrade discount, coupons and, for some plans, the credit for the unused time of the current plan |
**tax** | **int** | Tax in cents |
**total** | **int** | Amount after all discounts, including tax, before credits, in cents |
**creditsApplied** | **int** | Credits deducted from &#x60;total&#x60;, in cents: the credit for the unused time of the current plan on most plans, plus any credit balance on the account |
**amountDue** | **int** | &#x60;total&#x60; minus &#x60;credits_applied&#x60;: the amount charged to the payment method when the upgrade is ordered, in cents |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
