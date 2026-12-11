# # DNSV1ZoneRecordStoreRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name of the record: &#x60;@&#x60; for the domain itself, or a subdomain such as &#x60;www&#x60;. The full name (&#x60;www.example.com&#x60;) also works |
**type** | **string** | Type of the record |
**content** | **string** | Value of the record to add, e.g. an IP address for &#x60;A&#x60; or the text for &#x60;TXT&#x60; |
**ttl** | **int** | TTL (Time-To-Live) in seconds for every value of this name and type. Kept when omitted |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
