# # DNSV1ZoneDestroyRequestFiltersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name of the record |
**type** | **string** | Type of the record |
**content** | **string** | Value of the one record to delete, as returned by the zone records list. When omitted, every record with this name and type is deleted. When no record has this value, nothing is deleted and the response is &#x60;404&#x60;. When another value of this name and type is disabled, nothing is deleted and the response is &#x60;409&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
