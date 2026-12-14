# Hostinger\WordPressInstallationsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**checkIfWordPressInstallationsAreValidV1()**](WordPressInstallationsApi.md#checkIfWordPressInstallationsAreValidV1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations/check-is-valid | Check if WordPress installations are valid |
| [**deleteWordPressInstallationV1()**](WordPressInstallationsApi.md#deleteWordPressInstallationV1) | **DELETE** /api/hosting/v1/accounts/{username}/wordpress/{software} | Delete WordPress installation |
| [**deleteWordPressInstallationV2()**](WordPressInstallationsApi.md#deleteWordPressInstallationV2) | **DELETE** /api/hosting/v2/accounts/{username}/wordpress/{software} | Delete WordPress installation |
| [**detectWordPressInstallationsV1()**](WordPressInstallationsApi.md#detectWordPressInstallationsV1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations/detect | Detect WordPress installations |
| [**getInstallationJWTTokenV1()**](WordPressInstallationsApi.md#getInstallationJWTTokenV1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/jwt-token | Get installation JWT token |
| [**importWordPressWebsiteV1()**](WordPressInstallationsApi.md#importWordPressWebsiteV1) | **POST** /api/hosting/v1/accounts/{username}/websites/{domain}/wordpress/import | Import WordPress website |
| [**installWordPressV1()**](WordPressInstallationsApi.md#installWordPressV1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations | Install WordPress |
| [**listAvailableWordPressCoreUpdatesV1()**](WordPressInstallationsApi.md#listAvailableWordPressCoreUpdatesV1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/updates | List available WordPress core updates |
| [**listWordPressInstallationsV1()**](WordPressInstallationsApi.md#listWordPressInstallationsV1) | **GET** /api/hosting/v1/wordpress/installations | List WordPress installations |
| [**resetWordPressSiteURLV1()**](WordPressInstallationsApi.md#resetWordPressSiteURLV1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url/reset | Reset WordPress site URL |
| [**showWordPressCoreVersionV1()**](WordPressInstallationsApi.md#showWordPressCoreVersionV1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/version | Show WordPress core version |
| [**showWordPressSiteURLV1()**](WordPressInstallationsApi.md#showWordPressSiteURLV1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url | Show WordPress site URL |
| [**updateWordPressCoreV1()**](WordPressInstallationsApi.md#updateWordPressCoreV1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/update | Update WordPress core |


## `checkIfWordPressInstallationsAreValidV1()`

```php
checkIfWordPressInstallationsAreValidV1($username, $wordPressV1InstallationsCheckIsValidRequest): \Hostinger\Model\WordPressV1InstallationsCheckIsValidResultResource[]
```

Check if WordPress installations are valid

Check whether one or more WordPress installations are valid. An installation is valid when WordPress core is intact: its files are present and WordPress loads with plugins and themes skipped.  An error in a plugin or theme does not make an installation invalid, so a website that answers with an error can still be valid. To look for such an error, read the website's error log with GET /api/hosting/v1/accounts/{username}/websites/{domain}/error-logs.  Provide the WordPress installation (software) identifiers in the body. They can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$wordPressV1InstallationsCheckIsValidRequest = new \Hostinger\Model\WordPressV1InstallationsCheckIsValidRequest(); // \Hostinger\Model\WordPressV1InstallationsCheckIsValidRequest

try {
    $result = $apiInstance->checkIfWordPressInstallationsAreValidV1($username, $wordPressV1InstallationsCheckIsValidRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->checkIfWordPressInstallationsAreValidV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **wordPressV1InstallationsCheckIsValidRequest** | [**\Hostinger\Model\WordPressV1InstallationsCheckIsValidRequest**](../Model/WordPressV1InstallationsCheckIsValidRequest.md)|  | |

### Return type

[**\Hostinger\Model\WordPressV1InstallationsCheckIsValidResultResource[]**](../Model/WordPressV1InstallationsCheckIsValidResultResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteWordPressInstallationV1()`

```php
deleteWordPressInstallationV1($username, $software, $wordPressV1InstallationsDeleteInstallationRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete WordPress installation

Deprecated: use `DELETE /api/hosting/v2/accounts/{username}/wordpress/{software}` instead.  Delete the specified WordPress installation, with optional file and database removal. This removes all associated components including plugins, themes, staging websites and any other related data.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier
$wordPressV1InstallationsDeleteInstallationRequest = new \Hostinger\Model\WordPressV1InstallationsDeleteInstallationRequest(); // \Hostinger\Model\WordPressV1InstallationsDeleteInstallationRequest

try {
    $result = $apiInstance->deleteWordPressInstallationV1($username, $software, $wordPressV1InstallationsDeleteInstallationRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->deleteWordPressInstallationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |
| **wordPressV1InstallationsDeleteInstallationRequest** | [**\Hostinger\Model\WordPressV1InstallationsDeleteInstallationRequest**](../Model/WordPressV1InstallationsDeleteInstallationRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteWordPressInstallationV2()`

```php
deleteWordPressInstallationV2($username, $software, $wordPressV1InstallationsDeleteInstallationRequest): \Hostinger\Model\HostingV1JobsAcceptedJobResource
```

Delete WordPress installation

Delete the specified WordPress installation, with optional file and database removal. This removes all associated components including plugins, themes, staging websites and any other related data.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: the 202 response means the deletion is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while a deletion of the same installation is already queued or running. Poll that job until it finishes, then retry the request.  The deletion job fails if another change to the installation, such as a core update, is still running. Wait for that job to finish, then retry the deletion.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier
$wordPressV1InstallationsDeleteInstallationRequest = new \Hostinger\Model\WordPressV1InstallationsDeleteInstallationRequest(); // \Hostinger\Model\WordPressV1InstallationsDeleteInstallationRequest

try {
    $result = $apiInstance->deleteWordPressInstallationV2($username, $software, $wordPressV1InstallationsDeleteInstallationRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->deleteWordPressInstallationV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |
| **wordPressV1InstallationsDeleteInstallationRequest** | [**\Hostinger\Model\WordPressV1InstallationsDeleteInstallationRequest**](../Model/WordPressV1InstallationsDeleteInstallationRequest.md)|  | |

### Return type

[**\Hostinger\Model\HostingV1JobsAcceptedJobResource**](../Model/HostingV1JobsAcceptedJobResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `detectWordPressInstallationsV1()`

```php
detectWordPressInstallationsV1($username): \Hostinger\Model\CommonSuccessEmptyResource
```

Detect WordPress installations

Trigger a background scan to detect WordPress installations for the account.  This operation is asynchronous: a successful response only means the scan has been queued. Poll GET /api/hosting/v1/wordpress/installations to fetch the detected installations once the scan completes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

try {
    $result = $apiInstance->detectWordPressInstallationsV1($username);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->detectWordPressInstallationsV1: ', $e->getMessage(), PHP_EOL;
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

## `getInstallationJWTTokenV1()`

```php
getInstallationJWTTokenV1($username, $software): \Hostinger\Model\WordPressV1InstallationsJwtTokenResource
```

Get installation JWT token

Return a JWT token used to authenticate requests against the specified WordPress installation, including its MCP (Model Context Protocol) endpoint.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier

try {
    $result = $apiInstance->getInstallationJWTTokenV1($username, $software);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->getInstallationJWTTokenV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |

### Return type

[**\Hostinger\Model\WordPressV1InstallationsJwtTokenResource**](../Model/WordPressV1InstallationsJwtTokenResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importWordPressWebsiteV1()`

```php
importWordPressWebsiteV1($username, $domain, $wordPressV1InstallationsImportWordPressRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Import WordPress website

Import WordPress website to the specified domain.  WARNING: this overwrites the website's existing contents and cannot be undone — verify this is intended before calling this endpoint.  This endpoint allows you to import a WordPress website from archive and database files that have been uploaded to the website's directory.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$domain = mydomain.tld; // string | Domain name
$wordPressV1InstallationsImportWordPressRequest = new \Hostinger\Model\WordPressV1InstallationsImportWordPressRequest(); // \Hostinger\Model\WordPressV1InstallationsImportWordPressRequest

try {
    $result = $apiInstance->importWordPressWebsiteV1($username, $domain, $wordPressV1InstallationsImportWordPressRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->importWordPressWebsiteV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **domain** | **string**| Domain name | |
| **wordPressV1InstallationsImportWordPressRequest** | [**\Hostinger\Model\WordPressV1InstallationsImportWordPressRequest**](../Model/WordPressV1InstallationsImportWordPressRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `installWordPressV1()`

```php
installWordPressV1($username, $wordPressV1InstallationsInstallWordPressRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Install WordPress

Install WordPress on an existing website.  The website must already exist before calling this endpoint. To create a new website first, use POST /api/hosting/v1/orders/{order_id}/onboardings (`hosting_websites_create`) and poll GET /api/hosting/v1/onboardings (`hosting_websites_list-setups`) with the `domain` filter until its `status` is `completed`.  Send `type: headless` to turn a headless website (for example one created by `hosting_websites_create` with `type: headless_empty`) into a headless WordPress website: WordPress is installed into the `cms` directory with the Hostinger headless MU plugin and the website is marked as a headless WordPress website. `directory` is not allowed with it. The target website must be an empty headless website (`headless_empty`): the headless install rewrites the root `.htaccess`, so any other website, including a headless website that already has WordPress or a PocketBase backend, is rejected with 422. To replace a PocketBase backend with WordPress, delete it first with `Delete PocketBase backend`.  When `overwrite` is false (the default), the target directory (the document root, `directory` inside it, or `cms` for `type: headless`) must be empty: a directory holding any file other than Hostinger's placeholder `default.php` is rejected with 422, with the error under `errors.directory`. A directory that does not exist yet counts as empty and is created by the install.  WARNING: `overwrite: true` replaces the directory's existing files, including an existing WordPress site, and cannot be undone. Before sending it, check GET /api/hosting/v1/wordpress/installations (`wordpress_installations_list`) filtered by username and domain to make sure nothing there needs to be kept.  This operation is asynchronous: a successful response only means the install job has been queued, not that WordPress is ready. Installation typically takes 1-2 minutes. Poll GET /api/hosting/v1/wordpress/installations (`wordpress_installations_list`) filtered by username and domain to track progress. When the installation appears in that list, WordPress is ready.  Returns 422 when the account already uses all the databases its plan allows, unless `database.name` is an existing database on the account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$wordPressV1InstallationsInstallWordPressRequest = new \Hostinger\Model\WordPressV1InstallationsInstallWordPressRequest(); // \Hostinger\Model\WordPressV1InstallationsInstallWordPressRequest

try {
    $result = $apiInstance->installWordPressV1($username, $wordPressV1InstallationsInstallWordPressRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->installWordPressV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **wordPressV1InstallationsInstallWordPressRequest** | [**\Hostinger\Model\WordPressV1InstallationsInstallWordPressRequest**](../Model/WordPressV1InstallationsInstallWordPressRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAvailableWordPressCoreUpdatesV1()`

```php
listAvailableWordPressCoreUpdatesV1($username, $software): \Hostinger\Model\WordPressV1InstallationsUpdateResource[]
```

List available WordPress core updates

List available WordPress core updates for the specified installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier

try {
    $result = $apiInstance->listAvailableWordPressCoreUpdatesV1($username, $software);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->listAvailableWordPressCoreUpdatesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |

### Return type

[**\Hostinger\Model\WordPressV1InstallationsUpdateResource[]**](../Model/WordPressV1InstallationsUpdateResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listWordPressInstallationsV1()`

```php
listWordPressInstallationsV1($username, $domain, $ownership): \Hostinger\Model\WordPressV1InstallationsWordPressInstallationResource[]
```

List WordPress installations

List WordPress installations on shared and cloud web hosting accounts (the `/api/hosting/v1` family, identified by `username`) accessible to the authenticated client.  Agency Plan websites are not included. To work with WordPress on an Agency Plan website, list them with GET /api/agency-hosting/v1/websites?website_types=wordpress and read their details with GET /api/agency-hosting/v1/websites/{website_uid}/wordpress/settings. An account that only has Agency Plan websites receives an empty list from this endpoint.  Use this endpoint to discover existing WordPress installations and to poll for installation status after calling the install endpoint. When a newly requested installation appears in this list, WordPress is ready. Filter by username and domain to narrow results to a specific website.  Each installation includes a `valid` flag and, when invalid, a `validationError` describing why.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Filter by hosting account username
$domain = example.com; // string | Filter by domain name (case-insensitive substring match)
$ownership = owned; // string | Filter by ownership type. Defaults to \"owned\". Use \"all\" to include both owned and managed installations.

try {
    $result = $apiInstance->listWordPressInstallationsV1($username, $domain, $ownership);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->listWordPressInstallationsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Filter by hosting account username | [optional] |
| **domain** | **string**| Filter by domain name (case-insensitive substring match) | [optional] |
| **ownership** | **string**| Filter by ownership type. Defaults to \&quot;owned\&quot;. Use \&quot;all\&quot; to include both owned and managed installations. | [optional] |

### Return type

[**\Hostinger\Model\WordPressV1InstallationsWordPressInstallationResource[]**](../Model/WordPressV1InstallationsWordPressInstallationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resetWordPressSiteURLV1()`

```php
resetWordPressSiteURLV1($username, $software): \Hostinger\Model\CommonSuccessEmptyResource
```

Reset WordPress site URL

Resets the site URL of the WordPress installation: `site_url` and `home` are set to the domain and directory the installation is registered on. Use it when the site still links to another domain, for example after a domain change or a migration. It cannot be undone, so do not reset a site that is deliberately served from another domain. A disabled (suspended) account is refused.  When the old address is on another domain, it is also replaced across the database of the site. When the old address is on the domain of the installation and only its directory differs, the database content is left as it is. Nothing changes when neither of the two values is a valid URL.  The request is accepted and the reset runs afterwards; no result is returned. Confirm it after a minute or two with GET /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url: `site_url` and `home` then hold the domain and directory of the installation. If they have not changed after a few minutes, the reset did not apply and can be run again. That operation confirms the two values only: the database content is replaced after them and the outcome of that replacement is not reported.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier

try {
    $result = $apiInstance->resetWordPressSiteURLV1($username, $software);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->resetWordPressSiteURLV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `showWordPressCoreVersionV1()`

```php
showWordPressCoreVersionV1($username, $software): \Hostinger\Model\WordPressV1InstallationsVersionResource
```

Show WordPress core version

Show the WordPress core version for the specified installation, along with known vulnerabilities affecting it.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier

try {
    $result = $apiInstance->showWordPressCoreVersionV1($username, $software);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->showWordPressCoreVersionV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |

### Return type

[**\Hostinger\Model\WordPressV1InstallationsVersionResource**](../Model/WordPressV1InstallationsVersionResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `showWordPressSiteURLV1()`

```php
showWordPressSiteURLV1($username, $software): \Hostinger\Model\WordPressV1InstallationsSiteUrlResource
```

Show WordPress site URL

Returns the addresses the WordPress installation is set to use: `site_url` and `home`. Compare both with the domain of the installation to find one that still points to another domain, for example after a domain change or a migration. Such an installation can be reset with POST /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url/reset.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier

try {
    $result = $apiInstance->showWordPressSiteURLV1($username, $software);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->showWordPressSiteURLV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |

### Return type

[**\Hostinger\Model\WordPressV1InstallationsSiteUrlResource**](../Model/WordPressV1InstallationsSiteUrlResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateWordPressCoreV1()`

```php
updateWordPressCoreV1($username, $software, $wordPressV1InstallationsUpdateInstallationRequest): \Hostinger\Model\HostingV1JobsAcceptedJobResource
```

Update WordPress core

Update the WordPress core for the specified installation (minor update or a specific version).  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: the 202 response means the update is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while a core update of the same installation is already queued or running. Poll that job until it finishes, then retry the request.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\WordPressInstallationsApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$software = 1232456789; // string | WordPress installation (software) identifier
$wordPressV1InstallationsUpdateInstallationRequest = new \Hostinger\Model\WordPressV1InstallationsUpdateInstallationRequest(); // \Hostinger\Model\WordPressV1InstallationsUpdateInstallationRequest

try {
    $result = $apiInstance->updateWordPressCoreV1($username, $software, $wordPressV1InstallationsUpdateInstallationRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WordPressInstallationsApi->updateWordPressCoreV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **software** | **string**| WordPress installation (software) identifier | |
| **wordPressV1InstallationsUpdateInstallationRequest** | [**\Hostinger\Model\WordPressV1InstallationsUpdateInstallationRequest**](../Model/WordPressV1InstallationsUpdateInstallationRequest.md)|  | |

### Return type

[**\Hostinger\Model\HostingV1JobsAcceptedJobResource**](../Model/HostingV1JobsAcceptedJobResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
