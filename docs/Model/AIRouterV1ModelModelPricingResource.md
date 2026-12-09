# # AIRouterV1ModelModelPricingResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inputCostPerToken** | **string** | Credits (1 credit &#x3D; $0.01) per input token, 10 decimal places |
**outputCostPerToken** | **string** | Credits (1 credit &#x3D; $0.01) per output token, 10 decimal places |
**cacheReadCostPerToken** | **string** | Credits (1 credit &#x3D; $0.01) per input token read from the cache, 10 decimal places, &#x60;null&#x60; when not priced |
**cacheWriteCostPerToken** | **string** | Credits (1 credit &#x3D; $0.01) per input token written to the cache, 10 decimal places, &#x60;null&#x60; when not priced |
**cacheWrite1hCostPerToken** | **string** | Credits (1 credit &#x3D; $0.01) per input token written to the one-hour cache, 10 decimal places, &#x60;null&#x60; when not priced |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
