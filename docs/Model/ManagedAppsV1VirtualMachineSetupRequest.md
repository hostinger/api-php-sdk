# # ManagedAppsV1VirtualMachineSetupRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dataCenterId** | **int** | Data center to create the virtual machine in |
**catalogApplicationId** | **int** | Catalog app to deploy once the virtual machine is running. Leave it out for a virtual machine running Debian 13 with Docker and no app; a catalog app can be deployed onto it later |
**environment** | **string** | .env of the app, one KEY&#x3D;value per line. A setting the catalog generates, such as an access key or the time zone, gets a value when it is left out; a required setting without a value, or a hidden secret copied from Get application settings, is refused. For n8n, N8N_INSTANCE_OWNER_EMAIL and N8N_INSTANCE_OWNER_PASSWORD create the owner account: the password is stored only as a hash, and both settings are removed once the app runs. Only with catalog_application_id |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
