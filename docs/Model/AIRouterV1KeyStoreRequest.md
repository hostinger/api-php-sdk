# # AIRouterV1KeyStoreRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | API key name |
**budgetDaily** | **float** | Daily spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 |
**budgetMonthly** | **float** | Monthly spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 |
**blockedModels** | **string[]** | Model codes this key cannot call, from the AI Router model catalog |
**expiresAt** | **\DateTime** | When the key stops working, in the future and no later than 2038-01-19T03:14:07Z. &#x60;null&#x60; means it never expires |
**isStrictParameterMode** | **bool** | Strip request parameters the model does not support before it is called | [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
