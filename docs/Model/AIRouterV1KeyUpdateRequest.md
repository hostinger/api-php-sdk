# # AIRouterV1KeyUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**budgetDaily** | **float** | Daily spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 |
**budgetMonthly** | **float** | Monthly spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1. Must not be below &#x60;budget_daily&#x60; |
**blockedModels** | **string[]** | Model codes this key cannot call, from the AI Router model catalog. Replaces the current list; &#x60;null&#x60; clears it |
**expiresAt** | **\DateTime** | When the key stops working, in the future and no later than 2038-01-19T03:14:07Z. &#x60;null&#x60; means it never expires |
**isDefault** | **bool** | &#x60;true&#x60; makes this the account&#39;s default key and unsets the previous one; &#x60;false&#x60; on the current default key leaves the account without one |
**isStrictParameterMode** | **bool** | Strip request parameters the model does not support before it is called |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
