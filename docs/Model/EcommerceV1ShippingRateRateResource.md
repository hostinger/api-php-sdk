# # EcommerceV1ShippingRateRateResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The shipping rate ID. |
**name** | **string** | The rate name shoppers see at checkout. |
**amount** | **int** | Price in the smallest currency unit. Null when the provider calculates it at checkout. |
**minSubtotal** | **int** | The rate is offered from this cart subtotal (inclusive), in the smallest currency unit. |
**maxSubtotal** | **int** | The rate is offered below this cart subtotal (exclusive), in the smallest currency unit. |
**minWeight** | **int** | The rate is offered from this total cart weight in grams (inclusive). |
**maxWeight** | **int** | The rate is offered below this total cart weight in grams (exclusive). |
**preselected** | **bool** | Whether checkout selects this rate by default. |
**managedBy** | **string** | Null for a manual flat rate. Otherwise the provider that delivers the rate, e.g. &#x60;lp-express&#x60;; only providers returned by the shipping providers list can be managed here. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
