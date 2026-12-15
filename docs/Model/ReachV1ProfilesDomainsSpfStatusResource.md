# # ReachV1ProfilesDomainsSpfStatusResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  |
**record** | **string** | SPF record found on the domain, &#x60;null&#x60; when there is none. |
**isValid** | **bool** | &#x60;false&#x60; whenever &#x60;errors&#x60; is not empty. |
**totalLookups** | **int** | DNS lookups the record needs. |
**lookupLimit** | **int** | Most DNS lookups SPF allows. |
**errors** | [**\Hostinger\Model\ReachV1ProfilesDomainsSpfFindingResource[]**](ReachV1ProfilesDomainsSpfFindingResource.md) | Problems that make SPF fail. |
**warnings** | [**\Hostinger\Model\ReachV1ProfilesDomainsSpfFindingResource[]**](ReachV1ProfilesDomainsSpfFindingResource.md) | Problems that do not make SPF fail yet. |
**tree** | [**\Hostinger\Model\ReachV1ProfilesDomainsSpfTreeNodeResource**](ReachV1ProfilesDomainsSpfTreeNodeResource.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
