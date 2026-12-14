# Hostinger\HostingSSHApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**disableSSHAccessV1()**](HostingSSHApi.md#disableSSHAccessV1) | **POST** /api/hosting/v1/accounts/{username}/ssh/disable | Disable SSH access |
| [**enableSSHAccessV1()**](HostingSSHApi.md#enableSSHAccessV1) | **POST** /api/hosting/v1/accounts/{username}/ssh/enable | Enable SSH access |
| [**getSSHAccessStatusV1()**](HostingSSHApi.md#getSSHAccessStatusV1) | **GET** /api/hosting/v1/accounts/{username}/ssh/status | Get SSH access status |


## `disableSSHAccessV1()`

```php
disableSSHAccessV1($username): \Hostinger\Model\CommonSuccessEmptyResource
```

Disable SSH access

Turns off SSH access for the hosting account. SSH and SFTP logins to the account and running commands on it stop working until SSH is turned on again. Confirm with the user before calling it, because their own SSH and SFTP connections stop working too.  Check `Get SSH access status` first and skip the call when SSH is already off: a repeated call succeeds and applies the setting again. Turning SSH off closes an open terminal in hPanel.  Returns 422 on free trial plans and for demo accounts. Returns 404 when the hosting account does not exist or does not belong to the customer. Enabling and disabling share one limit of 10 calls per minute per API client (429 above that).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingSSHApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

try {
    $result = $apiInstance->disableSSHAccessV1($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingSSHApi->disableSSHAccessV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableSSHAccessV1()`

```php
enableSSHAccessV1($username): \Hostinger\Model\CommonSuccessEmptyResource
```

Enable SSH access

Turns on SSH access for the hosting account. It allows SSH and SFTP logins to the account from the internet and running commands on it, and it stays on until it is turned off with `Disable SSH access` or in hPanel. Confirm with the user before calling it.  Check `Get SSH access status` first and skip the call when SSH is already on: a repeated call succeeds and applies the setting again. Turning SSH on closes an open terminal in hPanel.  Returns 422 when the hosting plan has no SSH access, on free trial plans, when the account is disabled and for demo accounts. Returns 404 when the hosting account does not exist or does not belong to the customer. Enabling and disabling share one limit of 10 calls per minute per API client (429 above that).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingSSHApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

try {
    $result = $apiInstance->enableSSHAccessV1($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingSSHApi->enableSSHAccessV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSSHAccessStatusV1()`

```php
getSSHAccessStatusV1($username): \Hostinger\Model\HostingV1SshSshStatusResource
```

Get SSH access status

Returns whether SSH access is turned on for the hosting account. While it is off, SSH and SFTP logins to the account and running commands on it do not work.  Use `Enable SSH access` and `Disable SSH access` to change it. Returns 404 when the hosting account does not exist or does not belong to the customer.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingSSHApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

try {
    $result = $apiInstance->getSSHAccessStatusV1($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingSSHApi->getSSHAccessStatusV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |

### Return type

[**\Hostinger\Model\HostingV1SshSshStatusResource**](../Model/HostingV1SshSshStatusResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
