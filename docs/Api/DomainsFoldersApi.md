# Hostinger\DomainsFoldersApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addDomainsToFolderV1()**](DomainsFoldersApi.md#addDomainsToFolderV1) | **POST** /api/domains/v1/folders/{folderId}/domains | Add domains to folder |
| [**createDomainFolderV1()**](DomainsFoldersApi.md#createDomainFolderV1) | **POST** /api/domains/v1/folders | Create domain folder |
| [**deleteDomainFolderV1()**](DomainsFoldersApi.md#deleteDomainFolderV1) | **DELETE** /api/domains/v1/folders/{folderId} | Delete domain folder |
| [**getDomainFolderListV1()**](DomainsFoldersApi.md#getDomainFolderListV1) | **GET** /api/domains/v1/folders | Get domain folder list |
| [**removeDomainsFromFolderV1()**](DomainsFoldersApi.md#removeDomainsFromFolderV1) | **DELETE** /api/domains/v1/folders/{folderId}/domains | Remove domains from folder |
| [**updateDomainFolderV1()**](DomainsFoldersApi.md#updateDomainFolderV1) | **PATCH** /api/domains/v1/folders/{folderId} | Update domain folder |


## `addDomainsToFolderV1()`

```php
addDomainsToFolderV1($folderId, $domainsV1FolderManageDomainsRequest): \Hostinger\Model\DomainsV1FolderFolderResource
```

Add domains to folder

Add domains to a domain folder.  A domain is in one of your folders at a time: adding it to this folder removes it from your other folders. Domains that are not in your portfolio are skipped.  Use this endpoint to group domains of the portfolio in a folder.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DomainsFoldersApi(config: $config);
$folderId = 1234; // int | Folder ID
$domainsV1FolderManageDomainsRequest = new \Hostinger\Model\DomainsV1FolderManageDomainsRequest(); // \Hostinger\Model\DomainsV1FolderManageDomainsRequest

try {
    $result = $apiInstance->addDomainsToFolderV1($folderId, $domainsV1FolderManageDomainsRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainsFoldersApi->addDomainsToFolderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **folderId** | **int**| Folder ID | |
| **domainsV1FolderManageDomainsRequest** | [**\Hostinger\Model\DomainsV1FolderManageDomainsRequest**](../Model/DomainsV1FolderManageDomainsRequest.md)|  | |

### Return type

[**\Hostinger\Model\DomainsV1FolderFolderResource**](../Model/DomainsV1FolderFolderResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createDomainFolderV1()`

```php
createDomainFolderV1($domainsV1FolderStoreRequest): \Hostinger\Model\DomainsV1FolderFolderResource
```

Create domain folder

Create a domain folder.  Folder names are unique within an account, and an account can have up to 50 folders.  Use this endpoint to group domains in the portfolio.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DomainsFoldersApi(config: $config);
$domainsV1FolderStoreRequest = new \Hostinger\Model\DomainsV1FolderStoreRequest(); // \Hostinger\Model\DomainsV1FolderStoreRequest

try {
    $result = $apiInstance->createDomainFolderV1($domainsV1FolderStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainsFoldersApi->createDomainFolderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domainsV1FolderStoreRequest** | [**\Hostinger\Model\DomainsV1FolderStoreRequest**](../Model/DomainsV1FolderStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\DomainsV1FolderFolderResource**](../Model/DomainsV1FolderFolderResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteDomainFolderV1()`

```php
deleteDomainFolderV1($folderId): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete domain folder

Delete a domain folder.  The domains in the folder are not deleted; they are only removed from the folder.  Use this endpoint to remove folders that are no longer needed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DomainsFoldersApi(config: $config);
$folderId = 1234; // int | Folder ID

try {
    $result = $apiInstance->deleteDomainFolderV1($folderId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainsFoldersApi->deleteDomainFolderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **folderId** | **int**| Folder ID | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDomainFolderListV1()`

```php
getDomainFolderListV1(): \Hostinger\Model\DomainsV1FolderFolderResource[]
```

Get domain folder list

Retrieve the domain folders of your account.  Use this endpoint to view how domains in the portfolio are organized.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DomainsFoldersApi(config: $config);

try {
    $result = $apiInstance->getDomainFolderListV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainsFoldersApi->getDomainFolderListV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\DomainsV1FolderFolderResource[]**](../Model/DomainsV1FolderFolderResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeDomainsFromFolderV1()`

```php
removeDomainsFromFolderV1($folderId, $domainsV1FolderManageDomainsRequest): \Hostinger\Model\DomainsV1FolderFolderResource
```

Remove domains from folder

Remove domains from a domain folder.  The domains stay in your portfolio. Domains that are not in the folder are skipped.  Use this endpoint to take domains out of a folder.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DomainsFoldersApi(config: $config);
$folderId = 1234; // int | Folder ID
$domainsV1FolderManageDomainsRequest = new \Hostinger\Model\DomainsV1FolderManageDomainsRequest(); // \Hostinger\Model\DomainsV1FolderManageDomainsRequest

try {
    $result = $apiInstance->removeDomainsFromFolderV1($folderId, $domainsV1FolderManageDomainsRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainsFoldersApi->removeDomainsFromFolderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **folderId** | **int**| Folder ID | |
| **domainsV1FolderManageDomainsRequest** | [**\Hostinger\Model\DomainsV1FolderManageDomainsRequest**](../Model/DomainsV1FolderManageDomainsRequest.md)|  | |

### Return type

[**\Hostinger\Model\DomainsV1FolderFolderResource**](../Model/DomainsV1FolderFolderResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateDomainFolderV1()`

```php
updateDomainFolderV1($folderId, $domainsV1FolderUpdateRequest): \Hostinger\Model\DomainsV1FolderFolderResource
```

Update domain folder

Rename a domain folder or change its position in the folder list.  Only the fields sent are changed.  Use this endpoint to rename or reorder folders.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DomainsFoldersApi(config: $config);
$folderId = 1234; // int | Folder ID
$domainsV1FolderUpdateRequest = new \Hostinger\Model\DomainsV1FolderUpdateRequest(); // \Hostinger\Model\DomainsV1FolderUpdateRequest

try {
    $result = $apiInstance->updateDomainFolderV1($folderId, $domainsV1FolderUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainsFoldersApi->updateDomainFolderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **folderId** | **int**| Folder ID | |
| **domainsV1FolderUpdateRequest** | [**\Hostinger\Model\DomainsV1FolderUpdateRequest**](../Model/DomainsV1FolderUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\DomainsV1FolderFolderResource**](../Model/DomainsV1FolderFolderResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
