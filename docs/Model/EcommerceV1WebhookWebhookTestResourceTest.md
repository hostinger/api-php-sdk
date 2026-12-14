# # EcommerceV1WebhookWebhookTestResourceTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eventId** | **string** | Test event ID (&#x60;msg_test_&#x60; prefix); equal to the &#x60;webhook-id&#x60; header. |
**eventType** | **string** |  |
**statusCode** | **int** | Receiver HTTP status; null without a receiver response. |
**durationMs** | **int** |  |
**responseBody** | **string** | First 2048 bytes of the receiver response; null without a receiver response. |
**error** | **string** | Null only when the receiver answered 2xx. &#x60;receiver_http_&lt;status&gt;&#x60;: the receiver answered with that non-2xx status; &#x60;invocation_http_504&#x60; usually means it did not answer within 10 seconds. Treat an unknown code as a failure. |
**payload** | **string** | The exact signed request body, as a JSON string. Not stored. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
