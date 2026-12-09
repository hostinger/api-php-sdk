# # ManagedAppsV1ApplicationSaveSettingsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **string** | The whole docker-compose.yaml. It must parse as YAML, and the first published port must give its container port as a number (&#x60;\&quot;8080:3000\&quot;&#x60;); that service gets public port 80 |
**environment** | **string** | The whole .env, one KEY&#x3D;value per line, written as sent: keys left out are removed. A value of exactly &#x60;__REDACTED__&#x60; keeps the current value of that key |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
