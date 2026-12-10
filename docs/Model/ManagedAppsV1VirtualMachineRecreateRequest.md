# # ManagedAppsV1VirtualMachineRecreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**catalogApplicationId** | **int** | Catalog app to deploy on the recreated virtual machine; may be the app it already runs |
**environment** | **string** | .env of the app, one KEY&#x3D;value per line. A setting the catalog generates, such as an access key or the time zone, gets a value when it is left out; a required setting without a value, or a hidden secret copied from Get application settings, is refused. For n8n, N8N_INSTANCE_OWNER_EMAIL and N8N_INSTANCE_OWNER_PASSWORD create the owner account: the password is stored only as a hash, and both settings are removed once the app runs |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
