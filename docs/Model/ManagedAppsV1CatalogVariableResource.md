# # ManagedAppsV1CatalogVariableResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | .env variable name |
**label** | **string** |  |
**description** | **string** |  |
**type** | **string** |  |
**isInputVisible** | **bool** | Whether the user is expected to supply this value at setup |
**isRequired** | **bool** |  |
**role** | **string** | What the variable holds, &#x60;null&#x60; for a variable without a special role |
**provider** | **string** | AI provider whose key the variable holds, set only when &#x60;role&#x60; is &#x60;ai_provider_key&#x60;. Currently &#x60;ai-router&#x60;, &#x60;openai&#x60;, &#x60;anthropic&#x60;, &#x60;xai&#x60; or &#x60;gemini&#x60;; more are added as providers ship. |
**default** | **string** | Suggested value: generated for this virtual machine, or the catalog default |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
