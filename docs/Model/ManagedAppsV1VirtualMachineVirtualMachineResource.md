# # ManagedAppsV1VirtualMachineVirtualMachineResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Virtual machine ID |
**hostname** | **string** |  |
**dataCenter** | [**\Hostinger\Model\ManagedAppsV1DataCenterDataCenterResource**](ManagedAppsV1DataCenterDataCenterResource.md) |  |
**state** | **string** | &#x60;initial&#x60; until the virtual machine is set up |
**actionLock** | **string** | Whether an action is in progress on the virtual machine |
**domains** | [**\Hostinger\Model\ManagedAppsV1VirtualMachineDomainResource[]**](ManagedAppsV1VirtualMachineDomainResource.md) | Array of [&#x60;ManagedApps.V1.VirtualMachine.DomainResource&#x60;](#model/managedappsv1virtualmachinedomainresource) |
**ipAddresses** | **string[]** |  |
**cpuCount** | **int** |  |
**memoryBytes** | **int** |  |
**diskBytes** | **int** |  |
**bandwidthBytes** | **int** | Monthly bandwidth quota, &#x60;null&#x60; until one is assigned |
**applications** | [**\Hostinger\Model\ManagedAppsV1ApplicationApplicationResource[]**](ManagedAppsV1ApplicationApplicationResource.md) | Array of [&#x60;ManagedApps.V1.Application.ApplicationResource&#x60;](#model/managedappsv1applicationapplicationresource) |
**createdAt** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
