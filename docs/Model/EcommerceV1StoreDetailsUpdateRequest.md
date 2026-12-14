# # EcommerceV1StoreDetailsUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**companyName** | **string** | Legal company name printed on invoices. |
**companyEmail** | **string** | Store contact email. Order notifications go to it and shoppers see it. |
**language** | **string** | Store language: a code as returned (e.g. &#x60;EN&#x60;, &#x60;SA&#x60;) or a lowercase ISO 639-1 code, e.g. &#x60;ar&#x60; (Arabic, saved as &#x60;SA&#x60;). |
**companyAddress** | [**\Hostinger\Model\EcommerceV1StoreDetailsUpdateRequestCompanyAddress**](EcommerceV1StoreDetailsUpdateRequestCompanyAddress.md) |  |
**invoiceLogoUrl** | **string** | Logo URL: an https image already on the store CDN. Send null or an empty string to remove the logo. |
**measurementSystem** | **string** | Unit system for product weights and dimensions. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
