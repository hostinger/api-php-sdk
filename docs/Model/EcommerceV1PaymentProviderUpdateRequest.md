# # EcommerceV1PaymentProviderUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** | The name shoppers see at checkout, such as \&quot;Cash on delivery\&quot;. |
**description** | **string** | Instructions shown to shoppers who pick this method, such as bank details. Plain text or simple HTML. |
**methodType** | **string** | What kind of offline payment this is. |
**expressCheckoutEnabled** | **bool** | Stripe only. True shows wallet buttons such as Apple Pay and Google Pay at checkout. |
**applePayEnabled** | **bool** | Stripe only. Offers Apple Pay among the express checkout wallets; needs express checkout on. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
