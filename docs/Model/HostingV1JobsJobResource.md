# # HostingV1JobsJobResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Job ID (UUID) returned when the operation was started |
**operationName** | **string** | Operation the job performs, such as &#x60;wordpress.core.update&#x60; or &#x60;wordpress.maintenance.enable&#x60;. More operations may be added. |
**status** | **string** | &#x60;queued&#x60; until the job starts, then &#x60;running&#x60;. &#x60;succeeded&#x60; and &#x60;failed&#x60; are final. |
**error** | [**\Hostinger\Model\HostingV1JobsJobResourceError**](HostingV1JobsJobResourceError.md) |  |
**createdAt** | **\DateTime** | When the operation was started |
**updatedAt** | **\DateTime** | When the status last changed |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
