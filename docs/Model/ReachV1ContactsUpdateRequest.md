# # ReachV1ContactsUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **string** | An email cannot be removed: &#x60;null&#x60; keeps the current email. |
**name** | **string** |  |
**surname** | **string** |  |
**phone** | **string** | Phone number in E.164 format (leading \&quot;+\&quot; then 7-15 digits). Send &#x60;null&#x60; to remove it. A contact without an email must keep its phone. |
**subscriptionStatus** | **string** |  |
**note** | **string** |  |
**fields** | [**\Hostinger\Model\ReachV1ContactsBulkStoreRequestContactsInnerFieldsInner[]**](ReachV1ContactsBulkStoreRequestContactsInnerFieldsInner.md) | Set custom field values. Omit to leave untouched, send an empty array to clear them all. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
