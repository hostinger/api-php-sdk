# # ReachV1FormsFormDetailsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** |  |
**name** | **string** |  |
**status** | **string** | A &#x60;paused&#x60; form keeps its template online but stops accepting submissions. |
**type** | **string** |  |
**hasUnpublishedChanges** | **bool** | True when the latest saved design, or for a popup its latest saved settings, is not what visitors get. Take the changes live with the publish form operation, or drop them with the discard form changes operation. |
**template** | [**\Hostinger\Model\ReachV1FormsFormTemplateDetailsResource**](ReachV1FormsFormTemplateDetailsResource.md) |  |
**embed** | [**\Hostinger\Model\ReachV1FormsFormEmbedResource**](ReachV1FormsFormEmbedResource.md) |  |
**fields** | [**\Hostinger\Model\ReachV1FormsFormFieldResource[]**](ReachV1FormsFormFieldResource.md) | Custom contact fields the published design submits, in the order they appear. Built-in inputs (email, name, surname, phone) are not listed. Empty when the form has never been published. |
**tags** | [**\Hostinger\Model\ReachV1FormsFormTagResource[]**](ReachV1FormsFormTagResource.md) | Tags applied to every contact this form captures. |
**createdAt** | **\DateTime** |  |
**updatedAt** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
