# # EcommerceV1WebhookWebhookEventPayloadResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Event ID; equal to the &#x60;webhook-id&#x60; header. Samples use the &#x60;msg_sample_&#x60; prefix. |
**type** | **string** |  |
**schemaVersion** | **string** |  |
**occurredAt** | **\DateTime** |  |
**storeId** | **string** |  |
**salesChannelId** | **string** | Order and fulfillment events: the order&#39;s sales channel, or null. |
**salesChannelIds** | **string[]** | Product events: channels the product is visible on. |
**orderingKey** | **string** |  |
**version** | **string** |  |
**data** | **array<string,mixed>** | The event object: &#x60;order&#x60;, &#x60;fulfillment&#x60; or &#x60;product&#x60;, keyed by its kind. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
