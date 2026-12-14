# # EcommerceV1OrderOrderInvoiceResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The invoice ID. |
**type** | **string** | &#x60;sale&#x60;, or &#x60;full_cancel&#x60; for a document that cancels the invoice in &#x60;original_invoice_id&#x60;. |
**number** | **int** | The invoice&#39;s position in the store&#39;s numbering series. |
**displayNumber** | **string** | The invoice number as printed on the document. |
**originalInvoiceId** | **string** | The invoice a &#x60;full_cancel&#x60; document cancels; null for a sale. |
**issuedAt** | **\DateTime** | When the invoice was issued. |
**cancelledAt** | **\DateTime** | When the invoice was cancelled, or null. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
