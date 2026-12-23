# # ReachV1ContactsStoreRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **string** | Required when phone is not set. A new contact with an email is subscribed to emails, or is sent a confirmation email when double opt-in is enabled. |
**name** | **string** |  |
**surname** | **string** |  |
**phone** | **string** | Phone number in E.164 format (leading \&quot;+\&quot; then 7-15 digits). Required when email is not set. A new contact without an email is subscribed to WhatsApp, and is skipped when its phone already belongs to a contact. |
**note** | **string** |  |
**tagUuids** | **string[]** | Existing tags to attach to the created contact |
**fields** | [**\Hostinger\Model\ReachV1ContactsBulkStoreRequestContactsInnerFieldsInner[]**](ReachV1ContactsBulkStoreRequestContactsInnerFieldsInner.md) | Custom field values to set on the contact. When a contact with this email already exists, only fields that have no value yet are filled. Unknown field UUIDs and values that do not match the field type are skipped. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
