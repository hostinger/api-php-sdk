# # AIRouterV1BudgetUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**budgetDaily** | **float** | Account-wide daily spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 |
**budgetMonthly** | **float** | Account-wide monthly spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1. Must not be below &#x60;budget_daily&#x60; |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
