# # AIRouterV1KeyKeySecretResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | API key ID |
**name** | **string** |  |
**budgetDaily** | **string** | Daily spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited |
**budgetMonthly** | **string** | Monthly spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited |
**blockedModels** | **string[]** | Model codes this key cannot call |
**expiresAt** | **\DateTime** | When the key stops working, &#x60;null&#x60; when it never expires |
**isDefault** | **bool** | Whether this is the account&#39;s default key |
**isStrictParameterMode** | **bool** | Whether request parameters the model does not support are stripped before it is called |
**maskedApiKey** | **string** | Masked key for display, &#x60;null&#x60; when the plaintext key is not stored |
**createdAt** | **\DateTime** |  |
**apiKey** | **string** | Plaintext API key. Store it securely and pass it as a Bearer token to the AI Router |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
