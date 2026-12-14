# # EcommerceV1ProductProductTypeChangePreviewResourceProductsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The product ID. |
**title** | **string** | The product name. |
**currentType** | **string** | The type now. |
**outcome** | **string** | &#x60;convert&#x60; changes it, &#x60;unchanged&#x60; already has the type, &#x60;blocked&#x60; stops the whole change. |
**blockedReasons** | **string[]** | &#x60;multiple_variants&#x60;: reduce it to one variant before it can be digital. &#x60;free_price&#x60;: give it a price before it can be physical or service. &#x60;unsupported_current_type&#x60;: its type cannot be changed. |
**becomesDraft** | **bool** | It becomes Inactive because it turns digital without a file. |
**removedSalesChannels** | [**\Hostinger\Model\EcommerceV1ProductProductTypeChangePreviewResourceProductsInnerRemovedSalesChannelsInner[]**](EcommerceV1ProductProductTypeChangePreviewResourceProductsInnerRemovedSalesChannelsInner.md) | Sales channels it leaves because they do not sell the new type. |
**retainedUnusedData** | **string[]** | Data kept but no longer used: &#x60;shipping_details&#x60; (stock, weight, SKU) or &#x60;digital_files&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
