# Hostinger\DNSZoneApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addDNSRecordV1()**](DNSZoneApi.md#addDNSRecordV1) | **POST** /api/dns/v1/zones/{domain}/records | Add DNS record |
| [**deleteDNSRecordsV1()**](DNSZoneApi.md#deleteDNSRecordsV1) | **DELETE** /api/dns/v1/zones/{domain} | Delete DNS records |
| [**getDNSRecordsV1()**](DNSZoneApi.md#getDNSRecordsV1) | **GET** /api/dns/v1/zones/{domain} | Get DNS records |
| [**resetDNSRecordsV1()**](DNSZoneApi.md#resetDNSRecordsV1) | **POST** /api/dns/v1/zones/{domain}/reset | Reset DNS records |
| [**updateDNSRecordsV1()**](DNSZoneApi.md#updateDNSRecordsV1) | **PUT** /api/dns/v1/zones/{domain} | Update DNS records |
| [**updateOneDNSRecordV1()**](DNSZoneApi.md#updateOneDNSRecordV1) | **PATCH** /api/dns/v1/zones/{domain}/records | Update one DNS record |
| [**validateDNSRecordsV1()**](DNSZoneApi.md#validateDNSRecordsV1) | **POST** /api/dns/v1/zones/{domain}/validate | Validate DNS records |


## `addDNSRecordV1()`

```php
addDNSRecordV1($domain, $dNSV1ZoneRecordStoreRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Add DNS record

Add one DNS record to the selected domain.  This endpoint only adds. Other values with the same name and type (for example SPF and verification `TXT` records at `@`) are kept. `name` may be `@`, a subdomain such as `www`, or the full name (`www.example.com`), in any letter case.  All values with the same name and type share one TTL: `ttl`, when given, changes it for all of them; when omitted, the existing TTL is kept (a new name and type gets the default TTL for its type).  Adding a mail record (`MX`, or an SPF or DKIM `TXT`) to a domain without real mail records also removes the placeholder anti-spoofing records Hostinger adds to such domains (a null `MX` and a reject-all SPF and DMARC), because they would block the new mail setup.  The domain must have a DNS zone at Hostinger. If it has none, for example because its DNS is hosted by another provider, the response is `404` and nothing changes.  To change one existing value, use the update one DNS record endpoint. To remove one, use the delete DNS records endpoint with `content`.  Use this endpoint to add a record such as a verification `TXT`, an `MX` or a subdomain `A` record.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DNSZoneApi(config: $config);
$domain = mydomain.tld; // string | Domain name
$dNSV1ZoneRecordStoreRequest = new \Hostinger\Model\DNSV1ZoneRecordStoreRequest(); // \Hostinger\Model\DNSV1ZoneRecordStoreRequest

try {
    $result = $apiInstance->addDNSRecordV1($domain, $dNSV1ZoneRecordStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSZoneApi->addDNSRecordV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |
| **dNSV1ZoneRecordStoreRequest** | [**\Hostinger\Model\DNSV1ZoneRecordStoreRequest**](../Model/DNSV1ZoneRecordStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteDNSRecordsV1()`

```php
deleteDNSRecordsV1($domain, $dNSV1ZoneDestroyRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete DNS records

Delete DNS records for the selected domain.  Each filter selects records by `name` and `type`. Add `content` to delete only the one record with that value and keep the others; it is matched like in the update one DNS record endpoint, and if no record matches a filter's `content`, nothing is deleted and the response is `404`. If a disabled value would stay in a set that loses a value this way, nothing is deleted and the response is `409`, because deleting would enable it; change it in hPanel first. Without `content`, every record with that name and type is deleted, for example all `TXT` records at `@`, including SPF and verification records. Multiple filters can be provided with single request.  To change one value instead of deleting it, use the update one DNS record endpoint.  Use this endpoint to remove specific DNS records from domains.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DNSZoneApi(config: $config);
$domain = mydomain.tld; // string | Domain name
$dNSV1ZoneDestroyRequest = new \Hostinger\Model\DNSV1ZoneDestroyRequest(); // \Hostinger\Model\DNSV1ZoneDestroyRequest

try {
    $result = $apiInstance->deleteDNSRecordsV1($domain, $dNSV1ZoneDestroyRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSZoneApi->deleteDNSRecordsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |
| **dNSV1ZoneDestroyRequest** | [**\Hostinger\Model\DNSV1ZoneDestroyRequest**](../Model/DNSV1ZoneDestroyRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDNSRecordsV1()`

```php
getDNSRecordsV1($domain): \Hostinger\Model\DNSV1ZoneRecordResource[]
```

Get DNS records

Retrieve DNS zone records for a specific domain.  Use this endpoint to view current DNS configuration for domain management.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DNSZoneApi(config: $config);
$domain = mydomain.tld; // string | Domain name

try {
    $result = $apiInstance->getDNSRecordsV1($domain);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSZoneApi->getDNSRecordsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |

### Return type

[**\Hostinger\Model\DNSV1ZoneRecordResource[]**](../Model/DNSV1ZoneRecordResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resetDNSRecordsV1()`

```php
resetDNSRecordsV1($domain, $dNSV1ZoneResetRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Reset DNS records

Reset DNS zone to the default records.  Use this endpoint to restore domain DNS to original configuration.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DNSZoneApi(config: $config);
$domain = mydomain.tld; // string | Domain name
$dNSV1ZoneResetRequest = new \Hostinger\Model\DNSV1ZoneResetRequest(); // \Hostinger\Model\DNSV1ZoneResetRequest

try {
    $result = $apiInstance->resetDNSRecordsV1($domain, $dNSV1ZoneResetRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSZoneApi->resetDNSRecordsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |
| **dNSV1ZoneResetRequest** | [**\Hostinger\Model\DNSV1ZoneResetRequest**](../Model/DNSV1ZoneResetRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateDNSRecordsV1()`

```php
updateDNSRecordsV1($domain, $dNSV1ZoneUpdateRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Update DNS records

Deprecated: to add a record use the add DNS record endpoint, to change one value use the update one DNS record endpoint, to remove one value use the delete DNS records endpoint with `content`.  Update DNS records for the selected domain.  Using `overwrite = true` will replace existing records with the provided ones.  Otherwise existing records will be updated and new records will be added.  Use this endpoint to modify domain DNS configuration.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DNSZoneApi(config: $config);
$domain = mydomain.tld; // string | Domain name
$dNSV1ZoneUpdateRequest = new \Hostinger\Model\DNSV1ZoneUpdateRequest(); // \Hostinger\Model\DNSV1ZoneUpdateRequest

try {
    $result = $apiInstance->updateDNSRecordsV1($domain, $dNSV1ZoneUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSZoneApi->updateDNSRecordsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |
| **dNSV1ZoneUpdateRequest** | [**\Hostinger\Model\DNSV1ZoneUpdateRequest**](../Model/DNSV1ZoneUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateOneDNSRecordV1()`

```php
updateOneDNSRecordV1($domain, $dNSV1ZoneRecordUpdateRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Update one DNS record

Replace the value of exactly one DNS record of the selected domain.  The record is found by `name`, `type` and its current value in `content`, and its value is replaced with `new_content`. Every other value with the same name and type is kept. If no record matches, nothing changes and the response is `404`. `content` is matched the way the zone records list shows it; a trailing dot on `CNAME`, `MX`, `NS` and `SRV` targets and quotes around `TXT` values are optional, and names and targets are compared in any letter case (`TXT` text is compared exactly).  If any value with this name and type is disabled, the response is `409` and nothing changes, because writing the set back would enable it. Change such records with the update DNS records endpoint.  The record set is read and then written back, which is not atomic: a change made to the same name and type in between is overwritten. Do not change the same name and type in parallel.  To add a value, use the add DNS record endpoint. To remove one, use the delete DNS records endpoint with `content`.  Use this endpoint to change one record, such as an `A` record's IP address or one `TXT` value.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DNSZoneApi(config: $config);
$domain = mydomain.tld; // string | Domain name
$dNSV1ZoneRecordUpdateRequest = new \Hostinger\Model\DNSV1ZoneRecordUpdateRequest(); // \Hostinger\Model\DNSV1ZoneRecordUpdateRequest

try {
    $result = $apiInstance->updateOneDNSRecordV1($domain, $dNSV1ZoneRecordUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSZoneApi->updateOneDNSRecordV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |
| **dNSV1ZoneRecordUpdateRequest** | [**\Hostinger\Model\DNSV1ZoneRecordUpdateRequest**](../Model/DNSV1ZoneRecordUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateDNSRecordsV1()`

```php
validateDNSRecordsV1($domain, $dNSV1ZoneUpdateRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Validate DNS records

Validate DNS records prior to update for the selected domain.  If the validation is successful, the response will contain `200 Success` code. If there is validation error, the response will fail with `422 Validation error` code.  Use this endpoint to verify DNS record validity before applying changes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DNSZoneApi(config: $config);
$domain = mydomain.tld; // string | Domain name
$dNSV1ZoneUpdateRequest = new \Hostinger\Model\DNSV1ZoneUpdateRequest(); // \Hostinger\Model\DNSV1ZoneUpdateRequest

try {
    $result = $apiInstance->validateDNSRecordsV1($domain, $dNSV1ZoneUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DNSZoneApi->validateDNSRecordsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name | |
| **dNSV1ZoneUpdateRequest** | [**\Hostinger\Model\DNSV1ZoneUpdateRequest**](../Model/DNSV1ZoneUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
