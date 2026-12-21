# # ReachV1ProfilesProfileResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limits** | [**\Hostinger\Model\ReachV1ProfilesProfileResourceLimits**](ReachV1ProfilesProfileResourceLimits.md) |  |
**isTrial** | **bool** |  |
**expiresAt** | **\DateTime** |  |
**resourceId** | **int** |  |
**status** | **string** | Plan status: &#x60;active&#x60;, &#x60;suspended&#x60; or &#x60;deleted&#x60;. Applies to every profile in &#x60;profiles&#x60;; profiles have no status of their own. |
**profiles** | [**\Hostinger\Model\ReachV1ProfilesProfileResourceProfilesInner[]**](ReachV1ProfilesProfileResourceProfilesInner.md) | Profiles on this plan, from zero up to &#x60;limits.profiles_limit&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
