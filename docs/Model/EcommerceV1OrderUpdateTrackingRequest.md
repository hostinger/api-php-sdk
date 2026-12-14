# # EcommerceV1OrderUpdateTrackingRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tracking** | [**\Hostinger\Model\EcommerceV1OrderUpdateTrackingRequestTrackingInner[]**](EcommerceV1OrderUpdateTrackingRequestTrackingInner.md) | The fulfilment&#39;s complete tracking list. It replaces the current one. |
**fulfillmentId** | **string** | The fulfilment to update, from the order detail &#x60;fulfillments[].id&#x60;. Omit when the order has exactly one fulfilment that is not canceled. |
**notifyCustomer** | **bool** | Whether to email the customer about the tracking change. Defaults to true. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
