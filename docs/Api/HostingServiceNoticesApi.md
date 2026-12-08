# Hostinger\HostingServiceNoticesApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**listServiceNoticesV1()**](HostingServiceNoticesApi.md#listServiceNoticesV1) | **GET** /api/hosting/v1/service-notices | List service notices |


## `listServiceNoticesV1()`

```php
listServiceNoticesV1($page, $perPage, $orderIds, $types, $websiteDomains, $isInEffect): \Hostinger\Model\HostingListServiceNoticesV1200Response
```

List service notices

Returns the restrictions and suspensions on the Web and Cloud hosting plans the authenticated client owns or has full access to. It answers why a website is down, unreachable, suspended or showing a visitor check (captcha), and every parameter is optional.  Each item has a `type`: `recaptcha` (visitors pass a check before the website opens), `temporary_block` (requests are answered with HTTP 408 for a while), `ip_drop` (traffic to the server IP is dropped), `database_restriction` (the database's users cannot connect for a while) or `suspension` (one website or the whole plan is suspended). `scope` tells what it applies to, `is_in_effect` whether it applies right now, and `note` carries the message from Hostinger about it; for a suspension it explains the reason when there is a message for it.  Items in effect come first, then the newest. Ended ones are included; suspensions are listed from November 2026. Use `website_domains` to get what affects the given websites: their own items and the plan-wide ones (whole plan, account, server IP, database).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingServiceNoticesApi(config: $config);
$page = 1; // int | Page number
$perPage = 25; // int | Number of items per page
$orderIds = [12345,67890]; // int[] | Only notices of these orders
$types = ["suspension","ip_drop"]; // string[] | Only notices of these types
$websiteDomains = ["example.com"]; // string[] | Only what affects these websites: the notices on them and every notice of their plans (whole plan, account, server IP and database ones). Exact domains, a leading www. is ignored. At most 10.
$isInEffect = true; // bool | When true, returns only the notices that apply right now. When false, only the others. When omitted, all.

try {
    $result = $apiInstance->listServiceNoticesV1($page, $perPage, $orderIds, $types, $websiteDomains, $isInEffect);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingServiceNoticesApi->listServiceNoticesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Page number | [optional] |
| **perPage** | **int**| Number of items per page | [optional] [default to 25] |
| **orderIds** | [**int[]**](../Model/int.md)| Only notices of these orders | [optional] |
| **types** | [**string[]**](../Model/string.md)| Only notices of these types | [optional] |
| **websiteDomains** | [**string[]**](../Model/string.md)| Only what affects these websites: the notices on them and every notice of their plans (whole plan, account, server IP and database ones). Exact domains, a leading www. is ignored. At most 10. | [optional] |
| **isInEffect** | **bool**| When true, returns only the notices that apply right now. When false, only the others. When omitted, all. | [optional] |

### Return type

[**\Hostinger\Model\HostingListServiceNoticesV1200Response**](../Model/HostingListServiceNoticesV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
