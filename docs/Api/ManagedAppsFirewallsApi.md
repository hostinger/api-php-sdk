# Hostinger\ManagedAppsFirewallsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**activateFirewallOnVirtualMachineV1()**](ManagedAppsFirewallsApi.md#activateFirewallOnVirtualMachineV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/enable | Activate firewall on virtual machine |
| [**addFirewallRuleV1()**](ManagedAppsFirewallsApi.md#addFirewallRuleV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules | Add firewall rule |
| [**createFirewallV1()**](ManagedAppsFirewallsApi.md#createFirewallV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls | Create firewall |
| [**deactivateFirewallOnVirtualMachineV1()**](ManagedAppsFirewallsApi.md#deactivateFirewallOnVirtualMachineV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/disable | Deactivate firewall on virtual machine |
| [**editFirewallRuleV1()**](ManagedAppsFirewallsApi.md#editFirewallRuleV1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules/{ruleId} | Edit firewall rule |
| [**listFirewallsV1()**](ManagedAppsFirewallsApi.md#listFirewallsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls | List firewalls |
| [**removeFirewallRuleV1()**](ManagedAppsFirewallsApi.md#removeFirewallRuleV1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules/{ruleId} | Remove firewall rule |
| [**removeFirewallV1()**](ManagedAppsFirewallsApi.md#removeFirewallV1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId} | Remove firewall |
| [**renameFirewallV1()**](ManagedAppsFirewallsApi.md#renameFirewallV1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId} | Rename firewall |
| [**syncFirewallsV1()**](ManagedAppsFirewallsApi.md#syncFirewallsV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/sync | Sync firewalls |


## `activateFirewallOnVirtualMachineV1()`

```php
activateFirewallOnVirtualMachineV1($virtualMachineId, $firewallId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Activate firewall on virtual machine

Activate a firewall of a Managed apps virtual machine and apply its rules. From then on, inbound traffic that no rule allows is dropped; **a firewall without rules blocks all inbound traffic**, including the app's web address. The virtual machine must be running or stopped.  Returns the action that applies the rules. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$firewallId = 3; // int | Firewall ID

try {
    $result = $apiInstance->activateFirewallOnVirtualMachineV1($virtualMachineId, $firewallId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->activateFirewallOnVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **firewallId** | **int**| Firewall ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `addFirewallRuleV1()`

```php
addFirewallRuleV1($virtualMachineId, $firewallId, $managedAppsV1FirewallRuleStoreRequest): \Hostinger\Model\ManagedAppsV1FirewallFirewallResource
```

Add firewall rule

Add an allow rule to a firewall of a Managed apps virtual machine, up to 100 rules. On an enabled firewall the rule is not applied until you sync the firewalls.  Returns the firewall with its rules.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$firewallId = 3; // int | Firewall ID
$managedAppsV1FirewallRuleStoreRequest = new \Hostinger\Model\ManagedAppsV1FirewallRuleStoreRequest(); // \Hostinger\Model\ManagedAppsV1FirewallRuleStoreRequest

try {
    $result = $apiInstance->addFirewallRuleV1($virtualMachineId, $firewallId, $managedAppsV1FirewallRuleStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->addFirewallRuleV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **firewallId** | **int**| Firewall ID | |
| **managedAppsV1FirewallRuleStoreRequest** | [**\Hostinger\Model\ManagedAppsV1FirewallRuleStoreRequest**](../Model/ManagedAppsV1FirewallRuleStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1FirewallFirewallResource**](../Model/ManagedAppsV1FirewallFirewallResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createFirewallV1()`

```php
createFirewallV1($virtualMachineId, $managedAppsV1FirewallStoreRequest): \Hostinger\Model\ManagedAppsV1FirewallFirewallResource
```

Create firewall

Create a firewall on a Managed apps virtual machine. The firewall starts disabled and without rules. A virtual machine can have one firewall.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$managedAppsV1FirewallStoreRequest = new \Hostinger\Model\ManagedAppsV1FirewallStoreRequest(); // \Hostinger\Model\ManagedAppsV1FirewallStoreRequest

try {
    $result = $apiInstance->createFirewallV1($virtualMachineId, $managedAppsV1FirewallStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->createFirewallV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **managedAppsV1FirewallStoreRequest** | [**\Hostinger\Model\ManagedAppsV1FirewallStoreRequest**](../Model/ManagedAppsV1FirewallStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1FirewallFirewallResource**](../Model/ManagedAppsV1FirewallFirewallResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deactivateFirewallOnVirtualMachineV1()`

```php
deactivateFirewallOnVirtualMachineV1($virtualMachineId, $firewallId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Deactivate firewall on virtual machine

Deactivate a firewall of a Managed apps virtual machine, keeping its rules. With every firewall deactivated, all inbound traffic is allowed. The virtual machine must be running or stopped.  Returns the action that applies the change. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$firewallId = 3; // int | Firewall ID

try {
    $result = $apiInstance->deactivateFirewallOnVirtualMachineV1($virtualMachineId, $firewallId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->deactivateFirewallOnVirtualMachineV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **firewallId** | **int**| Firewall ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `editFirewallRuleV1()`

```php
editFirewallRuleV1($virtualMachineId, $firewallId, $ruleId, $managedAppsV1FirewallRuleStoreRequest): \Hostinger\Model\ManagedAppsV1FirewallFirewallResource
```

Edit firewall rule

Replace a rule of a firewall of a Managed apps virtual machine. On an enabled firewall the change is not applied until you sync the firewalls.  Returns the firewall with its rules.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$firewallId = 3; // int | Firewall ID
$ruleId = 12; // int | Firewall rule ID
$managedAppsV1FirewallRuleStoreRequest = new \Hostinger\Model\ManagedAppsV1FirewallRuleStoreRequest(); // \Hostinger\Model\ManagedAppsV1FirewallRuleStoreRequest

try {
    $result = $apiInstance->editFirewallRuleV1($virtualMachineId, $firewallId, $ruleId, $managedAppsV1FirewallRuleStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->editFirewallRuleV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **firewallId** | **int**| Firewall ID | |
| **ruleId** | **int**| Firewall rule ID | |
| **managedAppsV1FirewallRuleStoreRequest** | [**\Hostinger\Model\ManagedAppsV1FirewallRuleStoreRequest**](../Model/ManagedAppsV1FirewallRuleStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1FirewallFirewallResource**](../Model/ManagedAppsV1FirewallFirewallResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listFirewallsV1()`

```php
listFirewallsV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1FirewallFirewallResource[]
```

List firewalls

Retrieve the firewalls of a Managed apps virtual machine with their rules.  While any firewall is enabled, inbound traffic that no rule of an enabled firewall allows is dropped: both direct connections to the virtual machine and its web address.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->listFirewallsV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->listFirewallsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1FirewallFirewallResource[]**](../Model/ManagedAppsV1FirewallFirewallResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeFirewallRuleV1()`

```php
removeFirewallRuleV1($virtualMachineId, $firewallId, $ruleId): \Hostinger\Model\ManagedAppsV1FirewallFirewallResource
```

Remove firewall rule

Delete a rule of a firewall of a Managed apps virtual machine. **The rule cannot be restored.** On an enabled firewall the change is not applied until you sync the firewalls.  Returns the firewall with its rules.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$firewallId = 3; // int | Firewall ID
$ruleId = 12; // int | Firewall rule ID

try {
    $result = $apiInstance->removeFirewallRuleV1($virtualMachineId, $firewallId, $ruleId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->removeFirewallRuleV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **firewallId** | **int**| Firewall ID | |
| **ruleId** | **int**| Firewall rule ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1FirewallFirewallResource**](../Model/ManagedAppsV1FirewallFirewallResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeFirewallV1()`

```php
removeFirewallV1($virtualMachineId, $firewallId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Remove firewall

Delete a firewall of a Managed apps virtual machine with all its rules, and apply the rules of the firewalls left. **The firewall and its rules cannot be restored.** With no enabled firewall left, all inbound traffic is allowed. The virtual machine must be running or stopped.  Returns the action that applies the change. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$firewallId = 3; // int | Firewall ID

try {
    $result = $apiInstance->removeFirewallV1($virtualMachineId, $firewallId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->removeFirewallV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **firewallId** | **int**| Firewall ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renameFirewallV1()`

```php
renameFirewallV1($virtualMachineId, $firewallId, $managedAppsV1FirewallStoreRequest): \Hostinger\Model\ManagedAppsV1FirewallFirewallResource
```

Rename firewall

Rename a firewall of a Managed apps virtual machine.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$firewallId = 3; // int | Firewall ID
$managedAppsV1FirewallStoreRequest = new \Hostinger\Model\ManagedAppsV1FirewallStoreRequest(); // \Hostinger\Model\ManagedAppsV1FirewallStoreRequest

try {
    $result = $apiInstance->renameFirewallV1($virtualMachineId, $firewallId, $managedAppsV1FirewallStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->renameFirewallV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **firewallId** | **int**| Firewall ID | |
| **managedAppsV1FirewallStoreRequest** | [**\Hostinger\Model\ManagedAppsV1FirewallStoreRequest**](../Model/ManagedAppsV1FirewallStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1FirewallFirewallResource**](../Model/ManagedAppsV1FirewallFirewallResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `syncFirewallsV1()`

```php
syncFirewallsV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Sync firewalls

Apply the current rules of every enabled firewall of a Managed apps virtual machine, after rule changes left a firewall not synced. The virtual machine must be running or stopped.  Returns the sync action. Follow it with its ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsFirewallsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->syncFirewallsV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsFirewallsApi->syncFirewallsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
