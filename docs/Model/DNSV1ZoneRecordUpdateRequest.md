# # DNSV1ZoneRecordUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name of the record: &#x60;@&#x60; for the domain itself, or a subdomain such as &#x60;www&#x60; |
**type** | **string** | Type of the record |
**content** | **string** | Current value of the one record to change, as returned by the zone records list |
**newContent** | **string** | Value that replaces &#x60;content&#x60; |
**ttl** | **int** | TTL (Time-To-Live) in seconds for every value of this name and type. Kept when omitted |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
