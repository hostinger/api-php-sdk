# # EcommerceV1ShippingRateUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**providerId** | **string** | Omit to keep the rate&#39;s provider. &#x60;manual&#x60; for the store&#39;s own rate, or a carrier &#x60;id&#x60; from the shipping providers list. |
**name** | **string** | Omit to keep the name. Required when moving a carrier rate to &#x60;manual&#x60;. |
**amount** | **int** | New price in the smallest unit of the zone currency. 0 is free shipping. |
**minSubtotal** | **int** | Offer the rate from this cart subtotal (inclusive), in the smallest currency unit. 0 or null: no minimum. Use subtotal or weight conditions, not both. |
**maxSubtotal** | **int** | Offer the rate below this cart subtotal (exclusive), in the smallest currency unit. 0 or null: no maximum. |
**minWeight** | **int** | Offer the rate from this total cart weight in grams (inclusive). 0 or null: no minimum. |
**maxWeight** | **int** | Offer the rate below this total cart weight in grams (exclusive). 0 or null: no maximum. |
**preselected** | **bool** | Select this rate by default at checkout. Clears the default from other rates of the zone whose subtotal range overlaps. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
