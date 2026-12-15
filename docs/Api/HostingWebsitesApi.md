# Hostinger\HostingWebsitesApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createWebsiteV1()**](HostingWebsitesApi.md#createWebsiteV1) | **POST** /api/hosting/v1/websites | Create website |
| [**deleteWebsiteV1()**](HostingWebsitesApi.md#deleteWebsiteV1) | **DELETE** /api/hosting/v1/websites/{domain} | Delete website |
| [**deployStaticSiteArchiveV1()**](HostingWebsitesApi.md#deployStaticSiteArchiveV1) | **POST** /api/hosting/v1/accounts/{username}/websites/{domain}/deploy | Deploy static site archive |
| [**deployStaticSiteArchiveV2()**](HostingWebsitesApi.md#deployStaticSiteArchiveV2) | **POST** /api/hosting/v2/accounts/{username}/websites/{domain}/deploy | Deploy static site archive |
| [**generateWebsiteImagesV1()**](HostingWebsitesApi.md#generateWebsiteImagesV1) | **POST** /api/hosting/v1/accounts/{username}/websites/{domain}/content/images/generate | Generate website images |
| [**getWebsiteErrorLogsV1()**](HostingWebsitesApi.md#getWebsiteErrorLogsV1) | **GET** /api/hosting/v1/accounts/{username}/websites/{domain}/error-logs | Get website error logs |
| [**getWebsiteImageGenerationResultV1()**](HostingWebsitesApi.md#getWebsiteImageGenerationResultV1) | **GET** /api/hosting/v1/accounts/{username}/websites/{domain}/content/generations/{generation_id} | Get website image generation result |
| [**listWebsiteSetupsV1()**](HostingWebsitesApi.md#listWebsiteSetupsV1) | **GET** /api/hosting/v1/onboardings | List website setups |
| [**listWebsitesV1()**](HostingWebsitesApi.md#listWebsitesV1) | **GET** /api/hosting/v1/websites | List websites |
| [**startWebsiteSetupV1()**](HostingWebsitesApi.md#startWebsiteSetupV1) | **POST** /api/hosting/v1/orders/{order_id}/onboardings | Start website setup |


## `createWebsiteV1()`

```php
createWebsiteV1($hostingV1WebsitesCreateWebsiteRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Create website

Deprecated: use `POST /api/hosting/v1/orders/{order_id}/onboardings` (start website setup) instead. It takes the same `domain` and `datacenter_code`, can also install WordPress, and returns the created setup.  Create a new website for the authenticated client.  You must choose which hosting order to create this website on. Pass that order as `order_id` together with the domain name. List orders to see available IDs; the website is provisioned on that order's hosting plan.  Only Web and Cloud hosting orders are accepted. To create a website on an Agency Plan order, use `POST /api/agency-hosting/v1/orders/{order_id}/websites/setups`.  When the order has no hosting account yet, a new hosting account is set up first, in the datacenter given by `datacenter_code` or the order's default datacenter when it is omitted. Subsequent websites will be hosted on the same datacenter automatically.  Website creation is asynchronous and takes up to a few minutes. Poll the list website setups endpoint with the `domain` filter every 10 to 15 seconds and wait for `status: completed` before uploading files, deploying or creating databases. While the setup is `running`, endpoints that operate on the website may respond with `404` or `409`. `is_enabled` on the websites list reflects suspension, not readiness.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$hostingV1WebsitesCreateWebsiteRequest = new \Hostinger\Model\HostingV1WebsitesCreateWebsiteRequest(); // \Hostinger\Model\HostingV1WebsitesCreateWebsiteRequest

try {
    $result = $apiInstance->createWebsiteV1($hostingV1WebsitesCreateWebsiteRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->createWebsiteV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **hostingV1WebsitesCreateWebsiteRequest** | [**\Hostinger\Model\HostingV1WebsitesCreateWebsiteRequest**](../Model/HostingV1WebsitesCreateWebsiteRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteWebsiteV1()`

```php
deleteWebsiteV1($domain): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete website

This endpoint permanently removes a website and all of its data. This action cannot be undone. Before calling it, make sure the user understands the consequences and explicitly confirms that they want to proceed.  All website files, databases and related configuration will be removed. The hosting plan itself is kept, so a new website can be created on it afterwards.  Supported websites: main and addon domain websites on web hosting plans, Website Builder websites, and Hostinger Horizons websites and other applications hosted on the application platform (`u4s`). Parked domains and subdomains cannot be deleted with this endpoint, and Agency Plan websites are deleted with the Agency Plan delete website endpoint. The domain must be the exact website domain, not a preview domain or an alias. For `u4s` applications any of the application's domains is accepted, and the whole application is deleted with all of its domains.  Returns 404 when the domain does not exist or does not belong to the authenticated client. Returns 409 while the website is still being set up, or while its domain is being changed; retry after the `Retry-After` header. Returns 403 for a suspended application.  Website removal is processed asynchronously and can take a few minutes to complete. The response returns before the removal finishes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$domain = mydomain.tld; // string | Domain name

try {
    $result = $apiInstance->deleteWebsiteV1($domain);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->deleteWebsiteV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deployStaticSiteArchiveV1()`

```php
deployStaticSiteArchiveV1($username, $domain, $hostingV1WebsitesDeployArchiveRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Deploy static site archive

Deprecated: use `POST /api/hosting/v2/accounts/{username}/websites/{domain}/deploy` instead.  Deploy a static application from an archive file.  WARNING: this overwrites the website's existing contents and cannot be undone — verify this is intended before calling this endpoint.  This endpoint allows you to deploy a static application from an archive file that has been uploaded to the website's directory.  This only works for static sites (pre-built HTML/CSS/JS with no build step). For Node.js applications, use `Create NodeJS build from archive` instead, or `Start Node.js build` if the archive is already uploaded. For WordPress sites, use `Import WordPress website`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$domain = mydomain.tld; // string | Domain name
$hostingV1WebsitesDeployArchiveRequest = new \Hostinger\Model\HostingV1WebsitesDeployArchiveRequest(); // \Hostinger\Model\HostingV1WebsitesDeployArchiveRequest

try {
    $result = $apiInstance->deployStaticSiteArchiveV1($username, $domain, $hostingV1WebsitesDeployArchiveRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->deployStaticSiteArchiveV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **domain** | **string**| Domain name | |
| **hostingV1WebsitesDeployArchiveRequest** | [**\Hostinger\Model\HostingV1WebsitesDeployArchiveRequest**](../Model/HostingV1WebsitesDeployArchiveRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deployStaticSiteArchiveV2()`

```php
deployStaticSiteArchiveV2($username, $domain, $hostingV1WebsitesDeployArchiveRequest): \Hostinger\Model\HostingV1JobsAcceptedJobResource
```

Deploy static site archive

Deploy a static application from an archive file.  WARNING: this overwrites the website's existing contents and cannot be undone — verify this is intended before calling this endpoint.  This endpoint allows you to deploy a static application from an archive file that has been uploaded to the website's directory.  This only works for static sites (pre-built HTML/CSS/JS with no build step). For Node.js applications, use `Create NodeJS build from archive` instead, or `Start Node.js build` if the archive is already uploaded. For WordPress sites, use `Import WordPress website`.  This operation is asynchronous: the 202 response means the deploy is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while a deploy to the same website is already queued or running. Poll that job until it finishes, then retry the request.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$domain = mydomain.tld; // string | Domain name
$hostingV1WebsitesDeployArchiveRequest = new \Hostinger\Model\HostingV1WebsitesDeployArchiveRequest(); // \Hostinger\Model\HostingV1WebsitesDeployArchiveRequest

try {
    $result = $apiInstance->deployStaticSiteArchiveV2($username, $domain, $hostingV1WebsitesDeployArchiveRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->deployStaticSiteArchiveV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **domain** | **string**| Domain name | |
| **hostingV1WebsitesDeployArchiveRequest** | [**\Hostinger\Model\HostingV1WebsitesDeployArchiveRequest**](../Model/HostingV1WebsitesDeployArchiveRequest.md)|  | |

### Return type

[**\Hostinger\Model\HostingV1JobsAcceptedJobResource**](../Model/HostingV1JobsAcceptedJobResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `generateWebsiteImagesV1()`

```php
generateWebsiteImagesV1($username, $domain, $hostingV1ContentGenerateImagesRequest): \Hostinger\Model\HostingV1ContentGenerationResource
```

Generate website images

Start generating one or more images from a prompt and an image type with the Hostinger AI image generator, for any website of the hosting account, whatever its type. WordPress does not need to be installed on the website. Use it to get original images for a website you are building.  The generation runs asynchronously: the response is returned right away with `status: in-progress` and a `generation_id`. Poll GET /api/hosting/v1/accounts/{username}/websites/{domain}/content/generations/{generation_id} every few seconds until `status` is `completed` or `failed`.  A completed generation returns temporary image URLs together with the time they expire; download the images before then. Images are returned at exactly the requested size. Logos are transparent images cropped to the mark and ignore the requested size. The result gives the real `width` and `height` of each image.  Only one image generation can run per website at a time. A request sent while one is running returns 409 and starts nothing. The 409 does not include the ID of the running generation: if you have its `generation_id`, keep polling it; if you do not, wait for it to finish (up to a few minutes) and then send the request again. Do not retry a 409 right away. To get several images of the same kind, set `num_of_images` instead of sending several requests.  Starting a generation is limited to 10 requests per minute; above that the endpoint returns 429. Polling the result does not count towards this limit.  Provide the hosting account username and the website domain in the path. Both can be obtained from GET /api/hosting/v1/websites (the `username` and `domain` fields). A domain that is not a website of that account returns 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$domain = mydomain.tld; // string | Domain name
$hostingV1ContentGenerateImagesRequest = new \Hostinger\Model\HostingV1ContentGenerateImagesRequest(); // \Hostinger\Model\HostingV1ContentGenerateImagesRequest

try {
    $result = $apiInstance->generateWebsiteImagesV1($username, $domain, $hostingV1ContentGenerateImagesRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->generateWebsiteImagesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **domain** | **string**| Domain name | |
| **hostingV1ContentGenerateImagesRequest** | [**\Hostinger\Model\HostingV1ContentGenerateImagesRequest**](../Model/HostingV1ContentGenerateImagesRequest.md)|  | |

### Return type

[**\Hostinger\Model\HostingV1ContentGenerationResource**](../Model/HostingV1ContentGenerationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWebsiteErrorLogsV1()`

```php
getWebsiteErrorLogsV1($username, $domain, $limit): \Hostinger\Model\HostingV1WebsitesErrorLogsResource
```

Get website error logs

Returns the most recent lines of the website's web server error log, such as PHP errors and failed requests, most recent last. Use it to find out why a website answers with an error, for example HTTP 500.  `limit` counts lines, and one PHP fatal error takes four of them. A website with nothing logged returns an empty `logs` list. PHP errors are logged only while the `log_errors` PHP option of the website is on; turn it on by sending `{\"options\": {\"log_errors\": \"On\"}}` to PATCH /api/hosting/v1/accounts/{username}/websites/{domain}/php/options.  Lines are returned as logged and can hold visitor IP addresses and request paths.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$domain = mydomain.tld; // string | Domain name
$limit = 100; // int | How many of the most recent lines to return.

try {
    $result = $apiInstance->getWebsiteErrorLogsV1($username, $domain, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->getWebsiteErrorLogsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **domain** | **string**| Domain name | |
| **limit** | **int**| How many of the most recent lines to return. | [optional] [default to 100] |

### Return type

[**\Hostinger\Model\HostingV1WebsitesErrorLogsResource**](../Model/HostingV1WebsitesErrorLogsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWebsiteImageGenerationResultV1()`

```php
getWebsiteImageGenerationResultV1($username, $domain, $generationId): \Hostinger\Model\HostingV1ContentGenerationResource
```

Get website image generation result

Get the state and result of an AI image generation started for a website of the hosting account with POST /api/hosting/v1/accounts/{username}/websites/{domain}/content/images/generate. It works for any website of the account, with or without WordPress.  While the generation is still running only `status: in-progress` is returned and `result` is `null`; poll every few seconds. Once `completed`, `result` holds temporary image URLs together with the time they expire, so download the images before then. Each image comes with its real `width` and `height`; only a logo's differ from the requested size. A `failed` generation has no `result`; start a new one. Unknown or expired generation IDs return 404: a result is kept for about 10 minutes after the generation finishes. Polling is not subject to the 10 requests per minute limit of starting a generation.  Use the same hosting account username and website domain the generation was started with.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$username = u123456789; // string | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
$domain = mydomain.tld; // string | Domain name
$generationId = 9d4f8a1e-2b3c-4d5e-8f6a-7b8c9d0e1f2a; // string | Generation ID returned when the generation was started

try {
    $result = $apiInstance->getWebsiteImageGenerationResultV1($username, $domain, $generationId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->getWebsiteImageGenerationResultV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **username** | **string**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | |
| **domain** | **string**| Domain name | |
| **generationId** | **string**| Generation ID returned when the generation was started | |

### Return type

[**\Hostinger\Model\HostingV1ContentGenerationResource**](../Model/HostingV1ContentGenerationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listWebsiteSetupsV1()`

```php
listWebsiteSetupsV1($orderId, $subscriptionId, $domain): \Hostinger\Model\HostingV1OnboardingsOnboardingResource[]
```

List website setups

Returns the website setups started in the last 24 hours for the hosting accounts accessible to the authenticated client, newest first. Narrow the list with the `order_id`, `subscription_id` or `domain` filters.  Meant for polling right after creating a website or starting a website setup: the website shows up in the websites list before its server-side setup has finished, and while the setup is `running` endpoints that operate on that website may respond with `404` or `409`. Poll this endpoint with the `domain` filter every 10 to 15 seconds and wait for `status: completed` before uploading files, deploying or creating databases. `failed` means the setup stopped before finishing or has not reported progress for over an hour, and `error.message` then explains why when the reason is known (`null` otherwise). Setups older than 24 hours are not listed.  `type` is the website type the setup was started with (`wordpress`, `headless_empty`, `headless_wordpress`, `headless_ecommerce`, `headless_pocketbase`), or `null` for an empty website.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$orderId = 123; // int | Order ID
$subscriptionId = sub_abc123; // string | Filter by hosting order subscription ID
$domain = example.com; // string | Filter by domain name (exact match)

try {
    $result = $apiInstance->listWebsiteSetupsV1($orderId, $subscriptionId, $domain);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->listWebsiteSetupsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **int**| Order ID | [optional] |
| **subscriptionId** | **string**| Filter by hosting order subscription ID | [optional] |
| **domain** | **string**| Filter by domain name (exact match) | [optional] |

### Return type

[**\Hostinger\Model\HostingV1OnboardingsOnboardingResource[]**](../Model/HostingV1OnboardingsOnboardingResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listWebsitesV1()`

```php
listWebsitesV1($page, $perPage, $username, $orderId, $isEnabled, $domain, $websiteTypes): \Hostinger\Model\HostingListWebsitesV1200Response
```

List websites

Retrieve a paginated list of websites (CloudLinux, Builder, and Horizons) accessible to the authenticated client.  This endpoint returns websites from your hosting accounts as well as websites from other client hosting accounts that have shared access with you.  Each website includes a `website_type` field describing the type of website detected on the underlying platform (`wordpress`, `builder`, `horizons`, `nodejs`, or `other`). Some fields, such as `vhost_type` and `root_directory`, only apply to CloudLinux websites and are null for other platforms. `username` is null only for a website that is not on a hosting account.  Use `website_types` to list only websites of a given detected type, e.g. only WordPress websites (`website_types=wordpress`) or only Node.js websites (`website_types=nodejs`). Combine with the other available query parameters to filter by username, order ID, enabled status, or domain name for more targeted results.  A website appears in this list before its server-side setup has finished, and `is_enabled` reflects suspension, not readiness. To know when a newly created website is ready for file, deploy or database operations, poll the list website setups endpoint instead.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$page = 1; // int | Page number
$perPage = 25; // int | Number of items per page
$username = u123456789; // string | Filter by hosting account username
$orderId = 123; // int | Order ID
$isEnabled = true; // bool | Filter by enabled status
$domain = example.com; // string | Filter by domain name (case-insensitive substring match)
$websiteTypes = ["wordpress","nodejs"]; // string[] | Filter by detected website type, e.g. wordpress,nodejs. Accepts a comma-separated list.

try {
    $result = $apiInstance->listWebsitesV1($page, $perPage, $username, $orderId, $isEnabled, $domain, $websiteTypes);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->listWebsitesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Page number | [optional] |
| **perPage** | **int**| Number of items per page | [optional] [default to 25] |
| **username** | **string**| Filter by hosting account username | [optional] |
| **orderId** | **int**| Order ID | [optional] |
| **isEnabled** | **bool**| Filter by enabled status | [optional] |
| **domain** | **string**| Filter by domain name (case-insensitive substring match) | [optional] |
| **websiteTypes** | [**string[]**](../Model/string.md)| Filter by detected website type, e.g. wordpress,nodejs. Accepts a comma-separated list. | [optional] |

### Return type

[**\Hostinger\Model\HostingListWebsitesV1200Response**](../Model/HostingListWebsitesV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startWebsiteSetupV1()`

```php
startWebsiteSetupV1($orderId, $hostingV1OnboardingsStartOnboardingRequest): \Hostinger\Model\HostingV1OnboardingsOnboardingResource
```

Start website setup

Starts a website setup on a Web or Cloud hosting order and returns the created setup right away; the website itself is provisioned asynchronously. Poll the list website setups endpoint (`hosting_websites_list-setups`) with the `domain` filter every 10 to 15 seconds and wait for `status: completed` before uploading files, deploying or creating databases.  Omit `type` for an empty website. `type: wordpress` installs WordPress in the website root with the admin user, email and password from `wordpress`, the domain as the site title, and `en_US` when `wordpress.language` is omitted. The headless types (`headless_empty`, `headless_wordpress`, `headless_ecommerce`, `headless_pocketbase`) create a headless website; `headless_wordpress` additionally installs WordPress into the `cms` directory of the website root with generated credentials. `headless_pocketbase` marks the website as a headless PocketBase website but installs nothing: create its PocketBase backend with `Create PocketBase backend` (`POST /api/hosting/v1/accounts/{username}/websites/{domain}/pocketbase`) once the setup is `completed`. `headless_empty` installs nothing either: WordPress can be added later through `POST /api/hosting/v1/accounts/{username}/wordpress/installations` (`wordpress_installations_install`) with `type: headless`, or a PocketBase backend through the same PocketBase endpoint.  Omit `domain` to set the website up on a generated temporary free subdomain; the created setup returns it as `domain`. REST clients that need to know the free subdomain before the call, so a timed-out call can be looked up and retried on the same domain, can generate one through `POST /api/hosting/v1/domains/free-subdomains` and send it as `domain`. It is accepted for 24 hours, only from the client that generated it.  When the order has no hosting account yet, the setup creates one first, in the datacenter given by `datacenter_code` or the order's default datacenter when it is omitted. Returns 404 when the order does not exist or is not accessible to the authenticated client, and 409 with a `Retry-After` header while a setup for the same domain is still running.  Returns 422 `Website limit reached` when every website slot of the order's plan is taken, setups in progress included; the message names the plan, its limit and how many are in use. List the websites (`GET /api/hosting/v1/websites`, `hosting_websites_list`) and ask the user whether to delete one they no longer need or to upgrade the plan. Never delete a website without the user's explicit consent.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingWebsitesApi(config: $config);
$orderId = 12345; // int | Hosting order ID. List orders to find available IDs.
$hostingV1OnboardingsStartOnboardingRequest = new \Hostinger\Model\HostingV1OnboardingsStartOnboardingRequest(); // \Hostinger\Model\HostingV1OnboardingsStartOnboardingRequest

try {
    $result = $apiInstance->startWebsiteSetupV1($orderId, $hostingV1OnboardingsStartOnboardingRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingWebsitesApi->startWebsiteSetupV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **int**| Hosting order ID. List orders to find available IDs. | |
| **hostingV1OnboardingsStartOnboardingRequest** | [**\Hostinger\Model\HostingV1OnboardingsStartOnboardingRequest**](../Model/HostingV1OnboardingsStartOnboardingRequest.md)|  | |

### Return type

[**\Hostinger\Model\HostingV1OnboardingsOnboardingResource**](../Model/HostingV1OnboardingsOnboardingResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
