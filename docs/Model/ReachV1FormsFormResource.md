# # ReachV1FormsFormResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** |  |
**name** | **string** |  |
**status** | **string** | A &#x60;paused&#x60; form keeps its template online but stops accepting submissions. |
**type** | **string** |  |
**variant** | **string** | The popup&#39;s type, or null for an inline form. Only the forms list reports it: creating, updating and duplicating a form always return null here, even for a popup. |
**websites** | **string[]** | Domains the popup is limited to. Empty when it shows on every connected website, and for an inline form. Only the forms list reports it: creating, updating and duplicating a form always return an empty list here, even for a popup. |
**template** | [**\Hostinger\Model\ReachV1FormsFormTemplateResource**](ReachV1FormsFormTemplateResource.md) |  |
**createdAt** | **\DateTime** |  |
**updatedAt** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
