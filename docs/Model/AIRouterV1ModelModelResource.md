# # AIRouterV1ModelModelResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Model ID |
**code** | **string** | Model code to pass as &#x60;model&#x60; in AI Router requests and in a key&#39;s &#x60;blocked_models&#x60; |
**name** | **string** |  |
**ownedBy** | **string** | Model provider |
**isFeatured** | **bool** | Whether the model is highlighted in the catalog |
**labels** | **string[]** | Display labels, in catalog order |
**pricing** | [**\Hostinger\Model\AIRouterV1ModelModelPricingResource**](AIRouterV1ModelModelPricingResource.md) |  |
**maxInputTokens** | **int** | Most input tokens a request can send |
**maxOutputTokens** | **int** | Most tokens a response can contain |
**contextSize** | **int** | Context window in tokens |
**expirationDate** | **\DateTime** | When the model stops being available, &#x60;null&#x60; when no date is set |
**supportedParameters** | **string[]** | Request parameters the model accepts, &#x60;null&#x60; when not declared |
**supportedEndpoints** | **string[]** | AI Router endpoints the model can be called through |
**createdAt** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
