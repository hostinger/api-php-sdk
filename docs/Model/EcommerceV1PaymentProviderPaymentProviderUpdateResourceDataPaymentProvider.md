# # EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The store payment provider row ID. |
**providerId** | **string** | The payment gateway ID, e.g. stripe or manual. |
**title** | **string** | What the shopper sees at checkout, or null. |
**description** | **string** | A manual method&#39;s checkout instructions; null for gateways or when unset. |
**methodType** | **string** | A manual method&#39;s kind; null for gateways or when unset. |
**isEnabled** | **bool** | Whether the owner switched this method on. |
**status** | **string** | The connection status; null when it could not be checked. |
**statusReason** | **string** | Why the gateway restricted the account; null when it is not restricted. |
**setupStatus** | **string** | Why setup is pending; null when not applicable or unknown. May reflect a previous check when &#x60;status_stale&#x60; is true. |
**statusConfirmedAt** | **\DateTime** | When the gateway last confirmed the account status; null if never. |
**statusStale** | **bool** | Whether the last confirmed status is kept because a refresh failed. |
**showsAtCheckout** | **bool** | Whether the method shows at checkout. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
