# Hostinger\ManagedAppsSSHKeysApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addSSHKeysToVirtualMachineV1()**](ManagedAppsSSHKeysApi.md#addSSHKeysToVirtualMachineV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | Add SSH keys to virtual machine |
| [**listSSHKeysOnVirtualMachineV1()**](ManagedAppsSSHKeysApi.md#listSSHKeysOnVirtualMachineV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | List SSH keys on virtual machine |
| [**removeSSHKeysFromVirtualMachineV1()**](ManagedAppsSSHKeysApi.md#removeSSHKeysFromVirtualMachineV1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | Remove SSH keys from virtual machine |


## `addSSHKeysToVirtualMachineV1()`

```php
addSSHKeysToVirtualMachineV1($virtualMachineId, $managedAppsV1SshKeyStoreRequest): \Hostinger\Model\ManagedAppsV1SshKeySshKeyResource[]
```

Add SSH keys to virtual machine

Add SSH public keys to the `root` user of a Managed apps virtual machine, so their owners can log in with `ssh root@<IP address>`. Adding a key grants root access, right away. Adding a key that is already there replaces its comment. If any key is invalid, nothing is added. RSA and DSA keys are refused. The virtual machine must be running.  Returns every SSH key on the virtual machine after the change.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsSSHKeysApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$managedAppsV1SshKeyStoreRequest = new \Hostinger\Model\ManagedAppsV1SshKeyStoreRequest(); // \Hostinger\Model\ManagedAppsV1SshKeyStoreRequest

try {
    $result = $apiInstance->addSSHKeysToVirtualMachineV1($virtualMachineId, $managedAppsV1SshKeyStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsSSHKeysApi->addSSHKeysToVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **managedAppsV1SshKeyStoreRequest** | [**\Hostinger\Model\ManagedAppsV1SshKeyStoreRequest**](../Model/ManagedAppsV1SshKeyStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1SshKeySshKeyResource[]**](../Model/ManagedAppsV1SshKeySshKeyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSSHKeysOnVirtualMachineV1()`

```php
listSSHKeysOnVirtualMachineV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1SshKeySshKeyResource[]
```

List SSH keys on virtual machine

Retrieve the SSH public keys that can log in as `root` on a Managed apps virtual machine, read from the virtual machine itself. Keys added by hand inside the virtual machine are listed too. The virtual machine must be running.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsSSHKeysApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->listSSHKeysOnVirtualMachineV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsSSHKeysApi->listSSHKeysOnVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1SshKeySshKeyResource[]**](../Model/ManagedAppsV1SshKeySshKeyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeSSHKeysFromVirtualMachineV1()`

```php
removeSSHKeysFromVirtualMachineV1($virtualMachineId, $managedAppsV1SshKeyDestroyRequest): \Hostinger\Model\ManagedAppsV1SshKeySshKeyResource[]
```

Remove SSH keys from virtual machine

Remove SSH public keys from the `root` user of a Managed apps virtual machine, so they can no longer log in. The change is immediate and cannot be undone; add the key again to restore access. Removing a key that is not there changes nothing. The virtual machine must be running.  Returns every SSH key left on the virtual machine.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsSSHKeysApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$managedAppsV1SshKeyDestroyRequest = new \Hostinger\Model\ManagedAppsV1SshKeyDestroyRequest(); // \Hostinger\Model\ManagedAppsV1SshKeyDestroyRequest

try {
    $result = $apiInstance->removeSSHKeysFromVirtualMachineV1($virtualMachineId, $managedAppsV1SshKeyDestroyRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsSSHKeysApi->removeSSHKeysFromVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **managedAppsV1SshKeyDestroyRequest** | [**\Hostinger\Model\ManagedAppsV1SshKeyDestroyRequest**](../Model/ManagedAppsV1SshKeyDestroyRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1SshKeySshKeyResource[]**](../Model/ManagedAppsV1SshKeySshKeyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
