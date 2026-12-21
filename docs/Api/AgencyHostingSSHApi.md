# Hostinger\AgencyHostingSSHApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addWebsiteSSHKeyV1()**](AgencyHostingSSHApi.md#addWebsiteSSHKeyV1) | **POST** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys | Add website SSH key |
| [**deleteWebsiteSSHKeyV1()**](AgencyHostingSSHApi.md#deleteWebsiteSSHKeyV1) | **DELETE** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys/{key_uuid} | Delete website SSH key |
| [**disableWebsiteSSHPasswordV1()**](AgencyHostingSSHApi.md#disableWebsiteSSHPasswordV1) | **PATCH** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-password/disable | Disable website SSH password |
| [**enableWebsiteSSHPasswordV1()**](AgencyHostingSSHApi.md#enableWebsiteSSHPasswordV1) | **PATCH** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-password/enable | Enable website SSH password |
| [**listWebsiteSSHKeysV1()**](AgencyHostingSSHApi.md#listWebsiteSSHKeysV1) | **GET** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys | List website SSH keys |
| [**setWebsiteRemoteAccessModeV1()**](AgencyHostingSSHApi.md#setWebsiteRemoteAccessModeV1) | **PUT** /api/agency-hosting/v1/websites/{website_uid}/remote-access/mode | Set website remote access mode |


## `addWebsiteSSHKeyV1()`

```php
addWebsiteSSHKeyV1($websiteUid, $agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest): \Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessSshKeyResource
```

Add website SSH key

Authorizes an SSH public key to connect to the Agency Plan website over SSH and SFTP without a password, and returns the stored key. Confirm with the user before calling it, because whoever holds the matching private key gets shell access to the website and its files.  Send only the public key (one line, as in a `.pub` file). Never ask the user for, send or show a private key. Only ssh-ed25519, ecdsa-sha2-nistp256 and ssh-rsa of at least 3072 bits are accepted. Connecting with the key also needs remote access to be on: check `remote_access.mode` of `List Agency Plan websites`.  Returns 422 when the key is not a valid or strong enough public key, when the website already has the same key or a key with the same name, or already has 10 keys. Returns 403 when the website is suspended or locked.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AgencyHostingSSHApi(config: $config);
$websiteUid = zpwlGlp19; // string | Agency Plan website UID
$agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest = new \Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest(); // \Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest

try {
    $result = $apiInstance->addWebsiteSSHKeyV1($websiteUid, $agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgencyHostingSSHApi->addWebsiteSSHKeyV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **websiteUid** | **string**| Agency Plan website UID | |
| **agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest** | [**\Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest**](../Model/AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest.md)|  | |

### Return type

[**\Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessSshKeyResource**](../Model/AgencyHostingV1WebsitesRemoteAccessSshKeyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteWebsiteSSHKeyV1()`

```php
deleteWebsiteSSHKeyV1($websiteUid, $keyUuid): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete website SSH key

Removes an SSH public key from the Agency Plan website, so it can no longer connect over SSH and SFTP. The website's other keys keep working. Confirm with the user before calling it, because anyone using that key, including the user, loses access with it.  Identify the key by its `uuid` from `List website SSH keys`. When the website has no key with that `uuid` the call succeeds and changes nothing.  Returns 403 when the website is suspended or locked.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AgencyHostingSSHApi(config: $config);
$websiteUid = zpwlGlp19; // string | Agency Plan website UID
$keyUuid = 01931d6f-68f5-7b72-8d9e-09c6e1e6aa0e; // string | UUID of the SSH key, as returned by `List website SSH keys`.

try {
    $result = $apiInstance->deleteWebsiteSSHKeyV1($websiteUid, $keyUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgencyHostingSSHApi->deleteWebsiteSSHKeyV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **websiteUid** | **string**| Agency Plan website UID | |
| **keyUuid** | **string**| UUID of the SSH key, as returned by &#x60;List website SSH keys&#x60;. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `disableWebsiteSSHPasswordV1()`

```php
disableWebsiteSSHPasswordV1($websiteUid): \Hostinger\Model\CommonSuccessEmptyResource
```

Disable website SSH password

Turns off SSH and SFTP password login for the Agency Plan website, so only its SSH keys can connect. Remote access mode is not changed. Confirm with the user before calling it, because anyone connecting with the password, including the user, loses access that way.  Whether password login is on is `remote_access.ssh.is_password_enabled` of `List Agency Plan websites`.  Returns 403 when the website is suspended or locked.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AgencyHostingSSHApi(config: $config);
$websiteUid = zpwlGlp19; // string | Agency Plan website UID

try {
    $result = $apiInstance->disableWebsiteSSHPasswordV1($websiteUid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgencyHostingSSHApi->disableWebsiteSSHPasswordV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **websiteUid** | **string**| Agency Plan website UID | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableWebsiteSSHPasswordV1()`

```php
enableWebsiteSSHPasswordV1($websiteUid, $agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Enable website SSH password

Turns on SSH and SFTP password login for the Agency Plan website and sets the password. SSH keys keep working alongside it. Confirm with the user before calling it: prefer SSH keys, and ask the user to type the password rather than making one up.  Whether password login is on is `remote_access.ssh.is_password_enabled` of `List Agency Plan websites`.  Returns 422 when the password is too weak or remote access mode is `off`. Returns 403 when the website is suspended or locked.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AgencyHostingSSHApi(config: $config);
$websiteUid = zpwlGlp19; // string | Agency Plan website UID
$agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest = new \Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest(); // \Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest

try {
    $result = $apiInstance->enableWebsiteSSHPasswordV1($websiteUid, $agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgencyHostingSSHApi->enableWebsiteSSHPasswordV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **websiteUid** | **string**| Agency Plan website UID | |
| **agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest** | [**\Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest**](../Model/AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listWebsiteSSHKeysV1()`

```php
listWebsiteSSHKeysV1($websiteUid, $page, $perPage): \Hostinger\Model\AgencyHostingListWebsiteSSHKeysV1200Response
```

List website SSH keys

Lists the SSH public keys that can connect to the Agency Plan website over SSH and SFTP, with the name, SHA256 fingerprint and `uuid` each key is deleted by. The public key itself is never returned.  Connecting with a key also needs remote access to be on: `remote_access.mode` of `List Agency Plan websites` must not be `off`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AgencyHostingSSHApi(config: $config);
$websiteUid = zpwlGlp19; // string | Agency Plan website UID
$page = 1; // int | Page number
$perPage = 25; // int | Number of items per page

try {
    $result = $apiInstance->listWebsiteSSHKeysV1($websiteUid, $page, $perPage);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgencyHostingSSHApi->listWebsiteSSHKeysV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **websiteUid** | **string**| Agency Plan website UID | |
| **page** | **int**| Page number | [optional] |
| **perPage** | **int**| Number of items per page | [optional] [default to 25] |

### Return type

[**\Hostinger\Model\AgencyHostingListWebsiteSSHKeysV1200Response**](../Model/AgencyHostingListWebsiteSSHKeysV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setWebsiteRemoteAccessModeV1()`

```php
setWebsiteRemoteAccessModeV1($websiteUid, $agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Set website remote access mode

Sets how the Agency Plan website can be reached remotely: `off` closes SSH and SFTP, `sftp_only` allows file transfer only, and `ssh_and_sftp` allows shell and file transfer. Use `off` to close remote access once a deployment is done.  The current mode is `remote_access.mode` of `List Agency Plan websites`, so you can find websites left open and close them one by one. Setting the mode a website already has succeeds. Confirm with the user before turning access off, because their own SSH and SFTP connections stop working too. The SSH password setting is kept, so turning remote access back on restores it.  Returns 403 when the website is suspended or locked.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\AgencyHostingSSHApi(config: $config);
$websiteUid = zpwlGlp19; // string | Agency Plan website UID
$agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest = new \Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest(); // \Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest

try {
    $result = $apiInstance->setWebsiteRemoteAccessModeV1($websiteUid, $agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgencyHostingSSHApi->setWebsiteRemoteAccessModeV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **websiteUid** | **string**| Agency Plan website UID | |
| **agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest** | [**\Hostinger\Model\AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest**](../Model/AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
