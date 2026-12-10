# Hostinger\ManagedAppsApplicationsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteApplicationV1()**](ManagedAppsApplicationsApi.md#deleteApplicationV1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Delete application |
| [**deployApplicationV1()**](ManagedAppsApplicationsApi.md#deployApplicationV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/catalog/{catalogApplicationId}/deploy | Deploy application |
| [**getApplicationContainersV1()**](ManagedAppsApplicationsApi.md#getApplicationContainersV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/containers | Get application containers |
| [**getApplicationLogsV1()**](ManagedAppsApplicationsApi.md#getApplicationLogsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/logs | Get application logs |
| [**getApplicationSettingsV1()**](ManagedAppsApplicationsApi.md#getApplicationSettingsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Get application settings |
| [**listApplicationsV1()**](ManagedAppsApplicationsApi.md#listApplicationsV1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications | List applications |
| [**restartApplicationV1()**](ManagedAppsApplicationsApi.md#restartApplicationV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/restart | Restart application |
| [**runApplicationActionV1()**](ManagedAppsApplicationsApi.md#runApplicationActionV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/actions/{applicationAction} | Run application action |
| [**saveApplicationSettingsV1()**](ManagedAppsApplicationsApi.md#saveApplicationSettingsV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/deploy | Save application settings |
| [**startApplicationV1()**](ManagedAppsApplicationsApi.md#startApplicationV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/start | Start application |
| [**stopApplicationV1()**](ManagedAppsApplicationsApi.md#stopApplicationV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/stop | Stop application |
| [**updateApplicationV1()**](ManagedAppsApplicationsApi.md#updateApplicationV1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/update | Update application |


## `deleteApplicationV1()`

```php
deleteApplicationV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Delete application

Remove an installed app from its virtual machine with its containers, data volumes and project files, the .env included. The data cannot be restored. The virtual machine must be running.  Follow the returned action ID until it reaches `success` or `error`; the app is then gone from the installed apps.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->deleteApplicationV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->deleteApplicationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deployApplicationV1()`

```php
deployApplicationV1($virtualMachineId, $catalogApplicationId, $managedAppsV1ApplicationDeployRequest): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Deploy application

Deploy a catalog app on a Managed apps virtual machine that has no app, or redeploy the installed app with a new .env. A virtual machine runs one app, so do not deploy a different app next to the installed one: to switch apps, change the virtual machine's app instead. A redeploy keeps the docker-compose.yaml on the virtual machine. Settings the catalog generates get a new value when left out, so send the full current .env on a redeploy. A hidden secret line sent back exactly as Get application settings returned it keeps its current value on a redeploy and is refused on a new install.  Follow the returned action ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$catalogApplicationId = 6; // int | Catalog app ID
$managedAppsV1ApplicationDeployRequest = new \Hostinger\Model\ManagedAppsV1ApplicationDeployRequest(); // \Hostinger\Model\ManagedAppsV1ApplicationDeployRequest

try {
    $result = $apiInstance->deployApplicationV1($virtualMachineId, $catalogApplicationId, $managedAppsV1ApplicationDeployRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->deployApplicationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **catalogApplicationId** | **int**| Catalog app ID | |
| **managedAppsV1ApplicationDeployRequest** | [**\Hostinger\Model\ManagedAppsV1ApplicationDeployRequest**](../Model/ManagedAppsV1ApplicationDeployRequest.md)|  | [optional] |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getApplicationContainersV1()`

```php
getApplicationContainersV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ApplicationContainerResource[]
```

Get application containers

Read the state of every container of an installed app, such as `redis` restarting or the app `unhealthy`. The main service decides whether the app is ready; other services never fail an app action. The virtual machine must be running.  Use this endpoint to find which service keeps an app from working.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->getApplicationContainersV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->getApplicationContainersV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ApplicationContainerResource[]**](../Model/ManagedAppsV1ApplicationContainerResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getApplicationLogsV1()`

```php
getApplicationLogsV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ApplicationLogResource[]
```

Get application logs

Read the last 300 log lines of every container of an installed app, grouped by container and oldest first. When the logs are too large, a container keeps only its most recent lines behind a truncation notice; when Docker could not read them, an `[error]` item says why. The virtual machine must be running.  Use this endpoint to find out why an app does not start or misbehaves.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->getApplicationLogsV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->getApplicationLogsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ApplicationLogResource[]**](../Model/ManagedAppsV1ApplicationLogResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getApplicationSettingsV1()`

```php
getApplicationSettingsV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ApplicationApplicationSettingsResource
```

Get application settings

Read an installed app's docker-compose.yaml and current .env from its virtual machine. Only non-empty .env values whose key name contains TOKEN, KEY, SECRET or PASSWORD (in any letter case) come back hidden. All other .env values and the whole docker-compose.yaml are returned as stored. The virtual machine must be running.  Use this endpoint to review an app's configuration before changing it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->getApplicationSettingsV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->getApplicationSettingsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ApplicationApplicationSettingsResource**](../Model/ManagedAppsV1ApplicationApplicationSettingsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listApplicationsV1()`

```php
listApplicationsV1($virtualMachineId): \Hostinger\Model\ManagedAppsV1ApplicationApplicationResource[]
```

List applications

Retrieve the complete list of apps installed on a Managed apps virtual machine, with their Docker Compose project name, state and catalog app.  Use this endpoint to find the `project_name` of an installed app.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID

try {
    $result = $apiInstance->listApplicationsV1($virtualMachineId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->listApplicationsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ApplicationApplicationResource[]**](../Model/ManagedAppsV1ApplicationApplicationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restartApplicationV1()`

```php
restartApplicationV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Restart application

Restart an installed app's containers on its virtual machine. The containers are kept, so changes to the .env or images are not applied; save the settings or update the app for that. The virtual machine must be running.  The action finishes once the app is ready to use, which can take a few minutes. Follow it with the returned action ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->restartApplicationV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->restartApplicationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runApplicationActionV1()`

```php
runApplicationActionV1($virtualMachineId, $projectName, $applicationAction, $managedAppsV1ApplicationRunActionRequest): array<string,mixed>
```

Run application action

Run one action inside an installed app and get the app's answer, within about 45 seconds.  - OpenClaw: `gateway.status`, `gateway.restart`, `channels.{telegram|whatsapp}.status`,   `channels.{telegram|whatsapp}.settings.get`, `channels.{telegram|whatsapp}.settings.update`,   `channels.{telegram|whatsapp}.disconnect`, `channels.telegram.pairing.list`,   `channels.telegram.pairing.approve` (`params.code`) and `channels.whatsapp.pairing.{start|poll|cancel}`. - Hermes: `gateway.status` and `channels.telegram.{status|settings.get|settings.update|disconnect}`. - OpenClaw and Hermes: `models.auth.openai.{start|status|cancel|logout}`, the ChatGPT sign-in. - n8n: `gateway.status` and `owner.reset` (`params.email`, `params.password`: the owner's new sign-in;   the app is redeployed with it). - Paperclip: `gateway.status`.  `gateway.status` answers `offline` instead of an error when the virtual machine or the app is not running; other actions need a running virtual machine. A change waits up to 5 seconds for another change to the same app to finish.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app
$applicationAction = gateway.status; // string | Name of the app action, such as `gateway.status` or `channels.telegram.pairing.approve`
$managedAppsV1ApplicationRunActionRequest = new \Hostinger\Model\ManagedAppsV1ApplicationRunActionRequest(); // \Hostinger\Model\ManagedAppsV1ApplicationRunActionRequest

try {
    $result = $apiInstance->runApplicationActionV1($virtualMachineId, $projectName, $applicationAction, $managedAppsV1ApplicationRunActionRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->runApplicationActionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |
| **applicationAction** | **string**| Name of the app action, such as &#x60;gateway.status&#x60; or &#x60;channels.telegram.pairing.approve&#x60; | |
| **managedAppsV1ApplicationRunActionRequest** | [**\Hostinger\Model\ManagedAppsV1ApplicationRunActionRequest**](../Model/ManagedAppsV1ApplicationRunActionRequest.md)|  | [optional] |

### Return type

**array<string,mixed>**

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `saveApplicationSettingsV1()`

```php
saveApplicationSettingsV1($virtualMachineId, $projectName, $managedAppsV1ApplicationSaveSettingsRequest): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Save application settings

Save an installed app's docker-compose.yaml, .env or both, and redeploy the app with them. Read both with Get application settings first and send each file whole, with hidden secret lines exactly as returned. The virtual machine must be running.  All containers are recreated, so the app is down for a few seconds; data volumes keep their data. Follow the returned action ID until it reaches `success` or `error`: on `error` the files are saved but the deploy failed, and the app's logs say why.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app
$managedAppsV1ApplicationSaveSettingsRequest = new \Hostinger\Model\ManagedAppsV1ApplicationSaveSettingsRequest(); // \Hostinger\Model\ManagedAppsV1ApplicationSaveSettingsRequest

try {
    $result = $apiInstance->saveApplicationSettingsV1($virtualMachineId, $projectName, $managedAppsV1ApplicationSaveSettingsRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->saveApplicationSettingsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |
| **managedAppsV1ApplicationSaveSettingsRequest** | [**\Hostinger\Model\ManagedAppsV1ApplicationSaveSettingsRequest**](../Model/ManagedAppsV1ApplicationSaveSettingsRequest.md)|  | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startApplicationV1()`

```php
startApplicationV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Start application

Start an installed app's stopped containers on its virtual machine. The virtual machine must be running.  The action finishes once the app is ready to use, which can take a few minutes. Follow it with the returned action ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->startApplicationV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->startApplicationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `stopApplicationV1()`

```php
stopApplicationV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Stop application

Stop an installed app's containers on its virtual machine. Files, the .env and data volumes are kept, and a stopped app stays stopped when the virtual machine restarts. The virtual machine must be running.  Follow the returned action ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->stopApplicationV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->stopApplicationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateApplicationV1()`

```php
updateApplicationV1($virtualMachineId, $projectName): \Hostinger\Model\ManagedAppsV1ActionActionResource
```

Update application

Pull the latest images of an installed app and recreate its containers. Settings are not changed, and services pinned to an image tag keep that tag. The virtual machine must be running.  Follow the returned action ID until it reaches `success` or `error`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ManagedAppsApplicationsApi(config: $config);
$virtualMachineId = 0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f; // string | Virtual machine ID
$projectName = openclaw-x7k2; // string | Docker Compose project name of the installed app

try {
    $result = $apiInstance->updateApplicationV1($virtualMachineId, $projectName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedAppsApplicationsApi->updateApplicationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualMachineId** | **string**| Virtual machine ID | |
| **projectName** | **string**| Docker Compose project name of the installed app | |

### Return type

[**\Hostinger\Model\ManagedAppsV1ActionActionResource**](../Model/ManagedAppsV1ActionActionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
