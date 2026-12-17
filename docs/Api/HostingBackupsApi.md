# Hostinger\HostingBackupsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAccountBackupV1()**](HostingBackupsApi.md#createAccountBackupV1) | **POST** /api/hosting/v1/accounts/{username}/backups | Create account backup |
| [**listAccountBackupRequestsV1()**](HostingBackupsApi.md#listAccountBackupRequestsV1) | **GET** /api/hosting/v1/accounts/{username}/backups/requests | List account backup requests |
| [**listAccountBackupRestoresV1()**](HostingBackupsApi.md#listAccountBackupRestoresV1) | **GET** /api/hosting/v1/accounts/{username}/backups/restores | List account backup restores |
| [**listBackupSnapshotsV1()**](HostingBackupsApi.md#listBackupSnapshotsV1) | **GET** /api/hosting/v1/accounts/{username}/backups/snapshots | List backup snapshots |
| [**restoreDatabaseFromBackupV1()**](HostingBackupsApi.md#restoreDatabaseFromBackupV1) | **POST** /api/hosting/v1/accounts/{username}/backups/restores/databases | Restore database from backup |
| [**restoreFilesFromBackupV1()**](HostingBackupsApi.md#restoreFilesFromBackupV1) | **POST** /api/hosting/v1/accounts/{username}/backups/restores/files | Restore files from backup |


## `createAccountBackupV1()`

```php
createAccountBackupV1($username): \Hostinger\Model\HostingV1BackupsBackupRequestResource
```

Create account backup

Requests a new backup of the whole hosting account: its files and databases. Use it to take a fresh backup before changing a website, such as updating WordPress or its plugins.  The backup is created in the background: the response returns right away with the backup request in `status: pending`. Poll GET /api/hosting/v1/accounts/{username}/backups/requests every minute or so and find the request by its `id`: it becomes `completed` with the `archive_id` of the new backup, or `failed` with the reason in `error`. Requests are listed for a few hours only.  Only one backup of an account can be created at a time: while one is pending the endpoint returns 409 with its `backup_request_id`; follow that request instead of retrying.  A backup cannot be requested within 24 hours of the previous manual backup, or within 1 hour of an automatic one: the endpoint then returns 429 with a `Retry-After` header giving the seconds to wait. Do not retry before then.  Returns 422 when the hosting plan does not include manual backups: they come with Business and higher plans, not with Starter, Premium or free trial plans. Provide the hosting account username in the path; it can be obtained from GET /api/hosting/v1/websites (the `username` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingBackupsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

try {
    $result = $apiInstance->createAccountBackupV1($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingBackupsApi->createAccountBackupV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |

### Return type

[**\Hostinger\Model\HostingV1BackupsBackupRequestResource**](../Model/HostingV1BackupsBackupRequestResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAccountBackupRequestsV1()`

```php
listAccountBackupRequestsV1($username): \Hostinger\Model\HostingV1BackupsBackupRequestResource[]
```

List account backup requests

Returns the recent backup requests of the hosting account, newest first. Use it to follow a backup requested with POST /api/hosting/v1/accounts/{username}/backups: find the request by its `id`. It stays `pending` while the backup is created, then becomes `completed` with the `archive_id` of the new backup, or `failed` with the reason in `error`.  Backups requested through this API have the type `create`. The list can also contain `download_prepare` requests, which follow a backup being prepared for download in hPanel.  Requests are listed for a few hours only; a request that no longer appears is not running.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingBackupsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

try {
    $result = $apiInstance->listAccountBackupRequestsV1($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingBackupsApi->listAccountBackupRequestsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |

### Return type

[**\Hostinger\Model\HostingV1BackupsBackupRequestResource[]**](../Model/HostingV1BackupsBackupRequestResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAccountBackupRestoresV1()`

```php
listAccountBackupRestoresV1($username, $types): \Hostinger\Model\HostingV1BackupsBackupRestoreResource[]
```

List account backup restores

Returns the 10 most recent backup restores of the hosting account, newest first, in any status. Use it to check whether a restore is still `processing`, has `completed`, or has `failed`; a failed restore gives the reason in `error` and `error_code` when one was recorded. A restore of the account is running when any listed restore is `processing`.  Each restore says what it restored: `domain` for a website, `paths` for files and `database_name` for a database. Website and WordPress restores list their files and database steps under `children`, each with its own status.  Use `types` to list only restores of some types, e.g. `types=files,databases`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingBackupsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$types = ["files","databases"]; // string[] | Filter by restore type, e.g. files,databases. Accepts a comma-separated list. When omitted, restores of every type are listed.

try {
    $result = $apiInstance->listAccountBackupRestoresV1($username, $types);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingBackupsApi->listAccountBackupRestoresV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **types** | [**string[]**](../Model/string.md)| Filter by restore type, e.g. files,databases. Accepts a comma-separated list. When omitted, restores of every type are listed. | [optional] |

### Return type

[**\Hostinger\Model\HostingV1BackupsBackupRestoreResource[]**](../Model/HostingV1BackupsBackupRestoreResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listBackupSnapshotsV1()`

```php
listBackupSnapshotsV1($username, $types): \Hostinger\Model\HostingV1BackupsBackupSnapshotResource[]
```

List backup snapshots

Returns the snapshots of the hosting account's backups from the last 49 days, newest first. A backup is taken of the whole account at a point in time; each snapshot of it holds the files of the account or one database. Use it to tell which backups exist, of which type and from when.  Use `types` to list only snapshots of some types, e.g. `types=files,databases`. The list holds no download links.  To restore from a snapshot, pass its `archive_id` and `snapshot_id` to `Restore files from backup` or `Restore database from backup`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingBackupsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$types = ["files","databases"]; // string[] | Filter by snapshot type, e.g. files,databases. Accepts a comma-separated list. When omitted, snapshots of every type are listed.

try {
    $result = $apiInstance->listBackupSnapshotsV1($username, $types);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingBackupsApi->listBackupSnapshotsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **types** | [**string[]**](../Model/string.md)| Filter by snapshot type, e.g. files,databases. Accepts a comma-separated list. When omitted, snapshots of every type are listed. | [optional] |

### Return type

[**\Hostinger\Model\HostingV1BackupsBackupSnapshotResource[]**](../Model/HostingV1BackupsBackupSnapshotResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreDatabaseFromBackupV1()`

```php
restoreDatabaseFromBackupV1($username, $hostingV1BackupsRestoreDatabaseRequest): \Hostinger\Model\HostingV1BackupsStartedBackupRestoreResource
```

Restore database from backup

Restores one database of the hosting account from a `databases` backup snapshot, replacing its current content. Everything written to the database since the snapshot (new posts, orders, users, settings) is lost. Confirm with the user before calling it: tell them which database will be restored and from which snapshot date.  It restores no files, so website files (themes, plugins, uploads, wp-config.php) stay as they are now. For a full website restore, also call `Restore files from backup`.  Take `archive_id` and `snapshot_id` of a `databases` snapshot from `List backup snapshots` (`types=databases`); `database_name` is that snapshot's `name` up to its first dot, e.g. `u123456789_wordpress`. A database that no longer exists is recreated only while the account is below its plan's database limit.  The restore runs in the background: the response returns right away with the restore `id`. Poll `List account backup restores` every minute or so and find the restore by that `id` until its status is `completed` or `failed` (with the reason in `error`). Do not start the restore again while it is `processing`.  Only one restore of an account can run at a time: while any restore is `processing` the endpoint returns 409. Returns 404 when the snapshot is not a `databases` snapshot of the account, and 422 when `database_name` does not match the snapshot, when the database limit is reached, for demo accounts and for accounts being transferred or removed. Files and database restores share one limit of 10 calls per minute (429 above that). Provide the hosting account username in the path; it can be obtained from GET /api/hosting/v1/websites (the `username` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingBackupsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$hostingV1BackupsRestoreDatabaseRequest = new \Hostinger\Model\HostingV1BackupsRestoreDatabaseRequest(); // \Hostinger\Model\HostingV1BackupsRestoreDatabaseRequest

try {
    $result = $apiInstance->restoreDatabaseFromBackupV1($username, $hostingV1BackupsRestoreDatabaseRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingBackupsApi->restoreDatabaseFromBackupV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **hostingV1BackupsRestoreDatabaseRequest** | [**\Hostinger\Model\HostingV1BackupsRestoreDatabaseRequest**](../Model/HostingV1BackupsRestoreDatabaseRequest.md)|  | |

### Return type

[**\Hostinger\Model\HostingV1BackupsStartedBackupRestoreResource**](../Model/HostingV1BackupsStartedBackupRestoreResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreFilesFromBackupV1()`

```php
restoreFilesFromBackupV1($username, $hostingV1BackupsRestoreFilesRequest): \Hostinger\Model\HostingV1BackupsStartedBackupRestoreResource
```

Restore files from backup

Restores selected files and directories of the hosting account from a `files` backup snapshot, overwriting their current content. Changes made to those files since the snapshot are lost. Confirm with the user before calling it: tell them which paths will be restored and from which snapshot date.  It restores no database, so database content (WordPress posts, orders, users, settings) stays as it is now. For a full website restore, also call `Restore database from backup`.  Take `archive_id` and `snapshot_id` of a `files` snapshot from `List backup snapshots` (`types=files`). Each path starts with the account username, e.g. `u123456789/domains/example.com/public_html/`; directories end with `/`. The API cannot list a snapshot's contents, so pass only paths that existed when the snapshot was taken: a missing path fails the whole restore, and that shows only later as `failed` in `List account backup restores`.  The restore runs in the background: the response returns right away with the restore `id`. Poll `List account backup restores` every minute or so and find the restore by that `id` until its status is `completed` or `failed` (with the reason in `error`). Do not start the restore again while it is `processing`.  Only one restore of an account can run at a time: while any restore is `processing` the endpoint returns 409. Returns 404 when the snapshot is not a `files` snapshot of the account, and 422 for demo accounts and accounts being transferred or removed. Files and database restores share one limit of 10 calls per minute (429 above that). Provide the hosting account username in the path; it can be obtained from GET /api/hosting/v1/websites (the `username` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingBackupsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$hostingV1BackupsRestoreFilesRequest = new \Hostinger\Model\HostingV1BackupsRestoreFilesRequest(); // \Hostinger\Model\HostingV1BackupsRestoreFilesRequest

try {
    $result = $apiInstance->restoreFilesFromBackupV1($username, $hostingV1BackupsRestoreFilesRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingBackupsApi->restoreFilesFromBackupV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **hostingV1BackupsRestoreFilesRequest** | [**\Hostinger\Model\HostingV1BackupsRestoreFilesRequest**](../Model/HostingV1BackupsRestoreFilesRequest.md)|  | |

### Return type

[**\Hostinger\Model\HostingV1BackupsStartedBackupRestoreResource**](../Model/HostingV1BackupsStartedBackupRestoreResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
