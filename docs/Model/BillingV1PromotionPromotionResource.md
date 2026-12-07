# # BillingV1PromotionPromotionResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** | Promotion code to pass to the claim endpoint |
**name** | **string** | Promotion name |
**type** | **string** |  |
**item** | [**\Hostinger\Model\BillingV1PromotionPromotionItemResource**](BillingV1PromotionPromotionItemResource.md) |  |
**trialType** | **string** | Kind of trial, set only for &#x60;typed_trial&#x60; promotions; &#x60;null&#x60; otherwise |
**trialDurationDays** | **int** | How many days the trial lasts once claimed |
**expiresAt** | **\DateTime** | When the promotion stops being claimable |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
