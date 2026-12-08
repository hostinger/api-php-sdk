# # ManagedAppsV1CatalogCatalogApplicationDetailsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Catalog app ID |
**name** | **string** |  |
**slug** | **string** |  |
**category** | **string** |  |
**family** | **string** | Product the app belongs to; apps of one family are variants of the same product. Currently &#x60;openclaw&#x60;, &#x60;hermes&#x60;, &#x60;n8n&#x60; or &#x60;paperclip&#x60;; more are added as new apps ship. |
**channels** | [**\Hostinger\Model\ManagedAppsV1CatalogChannelResource[]**](ManagedAppsV1CatalogChannelResource.md) | Array of [&#x60;ManagedApps.V1.Catalog.ChannelResource&#x60;](#model/managedappsv1catalogchannelresource) |
**loginUsername** | **string** | Fixed username for signing in to the app, &#x60;null&#x60; when sign-in needs only the login secret |
**version** | **string** | Latest version the catalog offers, &#x60;null&#x60; when the app does not publish one |
**documentationUrl** | **string** |  |
**kbUrl** | **string** | Hostinger knowledge base article |
**isRecommended** | **bool** |  |
**variables** | [**\Hostinger\Model\ManagedAppsV1CatalogVariableResource[]**](ManagedAppsV1CatalogVariableResource.md) | Array of [&#x60;ManagedApps.V1.Catalog.VariableResource&#x60;](#model/managedappsv1catalogvariableresource) |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
