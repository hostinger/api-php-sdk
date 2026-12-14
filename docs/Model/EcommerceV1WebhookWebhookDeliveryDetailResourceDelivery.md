# # EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**endpointId** | **string** |  |
**eventId** | **string** | Event ID; equal to the &#x60;webhook-id&#x60; header and the envelope &#x60;id&#x60;. |
**eventType** | **string** |  |
**eventOccurredAt** | **\DateTime** |  |
**truncated** | **bool** | True when the delivered body was a pointer to the frozen payload; read the full payload with the event payload operation. |
**payloadExpiresAt** | **\DateTime** | After this time the payload and response snippets are cleared; audit metadata remains. |
**status** | **string** |  |
**attemptCount** | **int** |  |
**nextAttemptAt** | **\DateTime** | When the next attempt is due; null unless pending or retrying. |
**lastError** | **string** | Latest attempt failure code, or &#x60;retry_window_exhausted&#x60;; null before any failure and after success. &#x60;receiver_http_&lt;status&gt;&#x60;: the receiver answered with that non-2xx status. |
**cancellationReason** | **string** | Why the delivery stopped without being sent; a local decision, not a receiver failure. |
**cancelledAt** | **\DateTime** |  |
**completedAt** | **\DateTime** |  |
**createdAt** | **\DateTime** |  |
**updatedAt** | **\DateTime** |  |
**attempts** | [**\Hostinger\Model\EcommerceV1WebhookWebhookDeliveryAttemptResource[]**](EcommerceV1WebhookWebhookDeliveryAttemptResource.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
