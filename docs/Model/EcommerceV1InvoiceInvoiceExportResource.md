# # EcommerceV1InvoiceInvoiceExportResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archiveId** | **string** | The archive ID. |
**status** | **string** | &#x60;queued&#x60;: the archive is being prepared. &#x60;already_queued&#x60;: the same range was requested recently and that archive is still on its way; nothing new was queued. |
**from** | **string** | First day of the range. |
**to** | **string** | Last day of the range. |
**timeZone** | **string** | The time zone the days were counted in. |
**documentCount** | **int** | How many invoices the store issued in the range, including cancellation documents. |
**linkValidHours** | **int** | How long the emailed download link works, in hours. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
