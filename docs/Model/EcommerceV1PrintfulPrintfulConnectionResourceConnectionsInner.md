# # EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The Printful connection ID. |
**printfulStoreName** | **string** | The name of the connected store in Printful. |
**syncStatus** | **string** | &#x60;idle&#x60;: never synced. &#x60;in_progress&#x60;: a sync is running. &#x60;synced&#x60;: the last sync finished. &#x60;failed&#x60;: the last sync stopped; start a sync again. |
**lastSyncedAt** | **\DateTime** | When the last sync finished; null if it never finished. |
**requiresReauth** | **bool** | Whether Printful rejected the connection: product syncs and new Printful orders fail until the owner reconnects Printful at &#x60;admin_url&#x60;. Products and orders are kept meanwhile. |
**reauthReason** | **string** | Why Printful rejected the connection; null unless &#x60;requires_reauth&#x60; is true. &#x60;refresh_token_invalid&#x60;: Printful revoked the authorization. &#x60;store_not_found&#x60;: the Printful store was removed or is no longer valid. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
