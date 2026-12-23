# # ReachV1AutomationsStepsUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **string** | The concrete trigger, action, decision or delay this step performs. It must keep the step type: a trigger stays a trigger. |
**stepConfig** | **object** | Configuration keys to change, returned as &#x60;config&#x60; when you list the steps. It is merged into the current configuration (see the operation for the &#x60;decision&#x60; keys that replace each other), unless &#x60;value&#x60; changes too, which replaces the whole configuration. The shape depends on the step value: see the add automation step operation for examples, and list the automation steps to see the current configuration. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
