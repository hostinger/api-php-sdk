# # ManagedAppsV1ActionActionResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Action ID |
**virtualMachineId** | **string** | Virtual machine ID |
**action** | **string** | What the action does, such as &#x60;virtual_machine_restart&#x60; or &#x60;docker_compose_restart&#x60; |
**state** | **string** | &#x60;success&#x60; and &#x60;error&#x60; are final; the other states mean the action is queued or running |
**createdAt** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
