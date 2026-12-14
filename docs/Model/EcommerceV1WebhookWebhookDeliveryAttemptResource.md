# # EcommerceV1WebhookWebhookDeliveryAttemptResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**attemptNumber** | **int** |  |
**statusCode** | **int** | Receiver HTTP status; null without a receiver response. |
**durationMs** | **int** |  |
**responseBody** | **string** | First 2048 bytes of the receiver response; null when absent or after payload expiry. |
**error** | **string** | Null when the receiver answered 2xx; otherwise the failure code. |
**createdAt** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
