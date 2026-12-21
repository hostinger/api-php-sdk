# Hostinger\ReachProfilesApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**connectSendingDomainV1()**](ReachProfilesApi.md#connectSendingDomainV1) | **POST** /api/reach/v1/profiles/{profileUuid}/domains | Connect sending domain |
| [**createProfileV1()**](ReachProfilesApi.md#createProfileV1) | **POST** /api/reach/v1/profiles | Create profile |
| [**deleteSendingDomainV1()**](ReachProfilesApi.md#deleteSendingDomainV1) | **DELETE** /api/reach/v1/profiles/{profileUuid}/domains | Delete sending domain |
| [**getConnectedSendingDomainV1()**](ReachProfilesApi.md#getConnectedSendingDomainV1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains | Get connected sending domain |
| [**getProfileDomainDNSStatusV1()**](ReachProfilesApi.md#getProfileDomainDNSStatusV1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains/dns-status | Get profile domain DNS status |
| [**getProfileSettingsV1()**](ReachProfilesApi.md#getProfileSettingsV1) | **GET** /api/reach/v1/profiles/{profileUuid}/settings | Get profile settings |
| [**getRemainingPlanLimitsV1()**](ReachProfilesApi.md#getRemainingPlanLimitsV1) | **GET** /api/reach/v1/profiles/{profileUuid}/limits | Get remaining plan limits |
| [**getSendingDomainSPFStatusV1()**](ReachProfilesApi.md#getSendingDomainSPFStatusV1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains/spf | Get sending domain SPF status |
| [**getSendingDomainVerificationsV1()**](ReachProfilesApi.md#getSendingDomainVerificationsV1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains/verifications | Get sending domain verifications |
| [**listPlanFeatureAccessV1()**](ReachProfilesApi.md#listPlanFeatureAccessV1) | **GET** /api/reach/v1/profiles/{profileUuid}/features | List plan feature access |
| [**listProfilesV1()**](ReachProfilesApi.md#listProfilesV1) | **GET** /api/reach/v1/profiles | List Profiles |
| [**renameProfileV1()**](ReachProfilesApi.md#renameProfileV1) | **PATCH** /api/reach/v1/profiles/{profileUuid} | Rename profile |
| [**updateProfileSettingsV1()**](ReachProfilesApi.md#updateProfileSettingsV1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/settings | Update profile settings |
| [**updateSendingDomainV1()**](ReachProfilesApi.md#updateSendingDomainV1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/domains | Update sending domain |


## `connectSendingDomainV1()`

```php
connectSendingDomainV1($profileUuid, $reachV1ProfilesDomainsConnectRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Connect sending domain

Connect a sending domain to the profile so emails can be sent from addresses on it.  Connecting does not make the domain ready to send: check the DNS status endpoint next for records that are still missing. A domain the account owns or has already verified connects immediately. Any other domain starts a TXT ownership verification and returns `409`; the domain verifications endpoint lists the TXT record to add, and once the domain is listed there as verified, retry. Returns `409` (`CONNECTED_TO_ANOTHER_PROFILE`) when another of the customer's profiles has the domain - to move it, delete it from that profile first. Returns `422` when this profile already has a domain, another customer has it, the domain is blocked, or its ownership cannot be verified. An already connected domain is never replaced; to send from one of its subdomains, update the sending domain instead.  On success the sender address of draft and scheduled campaigns, and of published automation and double opt-in emails, moves onto the new domain in the background, keeping the part before the `@`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$reachV1ProfilesDomainsConnectRequest = new \Hostinger\Model\ReachV1ProfilesDomainsConnectRequest(); // \Hostinger\Model\ReachV1ProfilesDomainsConnectRequest

try {
    $result = $apiInstance->connectSendingDomainV1($profileUuid, $reachV1ProfilesDomainsConnectRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->connectSendingDomainV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **reachV1ProfilesDomainsConnectRequest** | [**\Hostinger\Model\ReachV1ProfilesDomainsConnectRequest**](../Model/ReachV1ProfilesDomainsConnectRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createProfileV1()`

```php
createProfileV1($reachV1ProfilesCreateRequest): \Hostinger\Model\ReachV1ProfilesCreatedProfileResource
```

Create profile

Create a new empty profile (workspace) on one of the customer's Reach plans.  Take `resource_id` from a plan in the list profiles endpoint. A plan holds at most `limits.profiles_limit` profiles, and the profiles on one plan share its sending limits. Use this when the customer wants a separate workspace, or when every existing profile is already used by another site, store or sending domain. Returns the new profile's `uuid`, which the other Reach endpoints take as `profileUuid`.  Fails with forbidden when the plan is not active or the API token is limited to one profile, with not found when the plan is not the customer's, and with `422` when the plan already has the maximum number of profiles. The new profile has no contacts, sending domain, connected site or store - connect them with the connect endpoints. Profiles cannot be deleted through the API.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$reachV1ProfilesCreateRequest = new \Hostinger\Model\ReachV1ProfilesCreateRequest(); // \Hostinger\Model\ReachV1ProfilesCreateRequest

try {
    $result = $apiInstance->createProfileV1($reachV1ProfilesCreateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->createProfileV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reachV1ProfilesCreateRequest** | [**\Hostinger\Model\ReachV1ProfilesCreateRequest**](../Model/ReachV1ProfilesCreateRequest.md)|  | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesCreatedProfileResource**](../Model/ReachV1ProfilesCreatedProfileResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSendingDomainV1()`

```php
deleteSendingDomainV1($profileUuid, $reachV1ProfilesDomainsDisconnectRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete sending domain

Disconnect the sending domain from the profile.  The domain record is removed, so the profile has no sending domain afterwards and campaigns cannot be sent until a domain is connected again. Sender addresses already stored on campaigns, automations and settings are left untouched and keep pointing at the removed domain. A domain that is not connected to the profile also succeeds, so success is not proof that anything was deleted. DNS records at the DNS provider are not removed. To switch domains, delete this one and connect the new one; to send from a subdomain of the same domain, update the sending domain instead. Confirm the domain with the customer before calling.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$reachV1ProfilesDomainsDisconnectRequest = new \Hostinger\Model\ReachV1ProfilesDomainsDisconnectRequest(); // \Hostinger\Model\ReachV1ProfilesDomainsDisconnectRequest

try {
    $result = $apiInstance->deleteSendingDomainV1($profileUuid, $reachV1ProfilesDomainsDisconnectRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->deleteSendingDomainV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **reachV1ProfilesDomainsDisconnectRequest** | [**\Hostinger\Model\ReachV1ProfilesDomainsDisconnectRequest**](../Model/ReachV1ProfilesDomainsDisconnectRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getConnectedSendingDomainV1()`

```php
getConnectedSendingDomainV1($profileUuid): \Hostinger\Model\ReachV1ProfilesDomainsSendingDomainResource
```

Get connected sending domain

Get the sending domain connected to the profile, its verification status and any suspended sender addresses.  Campaigns only go out once a domain is connected and active, so this is the cheapest way to check that precondition before building one. A profile with no domain connected returns the same shape with every field set to `null`. For the individual MX, SPF, DKIM and DMARC records behind the status, use the DNS status endpoint. A domain still waiting for ownership verification is not connected yet; the domain verifications endpoint lists its TXT record.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter

try {
    $result = $apiInstance->getConnectedSendingDomainV1($profileUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->getConnectedSendingDomainV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesDomainsSendingDomainResource**](../Model/ReachV1ProfilesDomainsSendingDomainResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getProfileDomainDNSStatusV1()`

```php
getProfileDomainDNSStatusV1($profileUuid): \Hostinger\Model\ReachV1ProfilesDomainsDnsStatusResource
```

Get profile domain DNS status

Retrieve the DNS configuration status for a profile's domain.  This endpoint reports the state of MX, SPF, DKIM and DMARC records, including the actual records found and the suggested records required for correct email delivery.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter

try {
    $result = $apiInstance->getProfileDomainDNSStatusV1($profileUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->getProfileDomainDNSStatusV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesDomainsDnsStatusResource**](../Model/ReachV1ProfilesDomainsDnsStatusResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getProfileSettingsV1()`

```php
getProfileSettingsV1($profileUuid): \Hostinger\Model\ReachV1ProfilesSettingsSettingsResource
```

Get profile settings

Get the profile's saved sender identity and brand details.  Read the default sender before creating a campaign instead of asking the customer, and reuse the brand fields when generating email content. Any field can be `null` for a profile that never filled its settings in. This does not check that the sending domain is verified, use the connected sending domain endpoint for that.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter

try {
    $result = $apiInstance->getProfileSettingsV1($profileUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->getProfileSettingsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesSettingsSettingsResource**](../Model/ReachV1ProfilesSettingsSettingsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRemainingPlanLimitsV1()`

```php
getRemainingPlanLimitsV1($profileUuid): \Hostinger\Model\ReachV1ProfilesPlanLimitsResource
```

Get remaining plan limits

Get how much of the plan is left for the current period.  Two things to keep in mind before you build alerting on this. The period is a calendar month rather than a billing anniversary, so the counters reset on the 1st no matter when the subscription started. And usage is tracked per order, so every profile on the same order shares one pool and reports the same numbers here. Only the current period is available, past usage is not kept.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter

try {
    $result = $apiInstance->getRemainingPlanLimitsV1($profileUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->getRemainingPlanLimitsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesPlanLimitsResource**](../Model/ReachV1ProfilesPlanLimitsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSendingDomainSPFStatusV1()`

```php
getSendingDomainSPFStatusV1($profileUuid): \Hostinger\Model\ReachV1ProfilesDomainsSpfStatusResource
```

Get sending domain SPF status

Look up the live SPF record of the profile's connected sending domain and explain what is wrong with it.  Every `include` and `redirect` is followed. `is_valid` is `false` whenever `errors` is not empty; each error and warning is a machine `code` (for example `spf.multiple_records`, `spf.lookup_limit_exceeded`, `spf.include_no_record`) with the `params` needed to explain it, such as the offending domain. `total_lookups` counts the DNS lookups the record needs against the SPF limit in `lookup_limit`, and `tree` is the expanded record, for pointing at the include that causes a problem.  Use it when the DNS status endpoint reports SPF as not valid, to explain why. The fix itself is the suggested SPF value from the DNS status, which replaces the current record. Returns `422` (`DOMAIN_NOT_FOUND`) when no domain is connected. Read-only: it changes no DNS record and does not check MX, DKIM or DMARC.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter

try {
    $result = $apiInstance->getSendingDomainSPFStatusV1($profileUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->getSendingDomainSPFStatusV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesDomainsSpfStatusResource**](../Model/ReachV1ProfilesDomainsSpfStatusResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSendingDomainVerificationsV1()`

```php
getSendingDomainVerificationsV1($profileUuid): \Hostinger\Model\ReachV1ProfilesDomainsVerificationsResource
```

Get sending domain verifications

List the domain ownership verifications of the customer's account, grouped into `pending` and `verified`.  Use it after connecting a sending domain returned `409` because its ownership is not verified yet. For a pending domain, the customer adds a TXT record at the root of the domain (name `@`) whose value is the `records` entry of the verification with `type` `TXT`; other verification types can be ignored. Once the domain is listed under `verified`, connect it again with the same domain. DNS changes can take a while to propagate, so a domain still pending right after the record was added may only need another check later. Verification works on the registrable domain, so `mail.example.com` is listed as `example.com`.  The list covers the whole account, not only this profile, and is empty when the token's access is limited to some of the account's services. It does not start a verification (connecting the domain does) and does not check the sending records; use the DNS status endpoint for those.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter

try {
    $result = $apiInstance->getSendingDomainVerificationsV1($profileUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->getSendingDomainVerificationsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesDomainsVerificationsResource**](../Model/ReachV1ProfilesDomainsVerificationsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPlanFeatureAccessV1()`

```php
listPlanFeatureAccessV1($profileUuid): \Hostinger\Model\ReachV1ProfilesFeaturesPlanFeatureResource[]
```

List plan feature access

List which plan features the profile can use.  This is the feature lock matrix, not a usage quota. `available` means the feature can be used right now and `locked` means it is not part of the base plan, so an upgrade is needed. For remaining emails, recipients and AI credits use the limits endpoint instead.  Worth checking before building something that cannot be activated afterwards, such as an automation on a plan without automation activation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter

try {
    $result = $apiInstance->listPlanFeatureAccessV1($profileUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->listPlanFeatureAccessV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesFeaturesPlanFeatureResource[]**](../Model/ReachV1ProfilesFeaturesPlanFeatureResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listProfilesV1()`

```php
listProfilesV1(): \Hostinger\Model\ReachV1ProfilesProfileResource[]
```

List Profiles

This endpoint returns the client's Reach plans (subscriptions), not profiles. Each plan lists its profiles, from zero up to `limits.profiles_limit`, in its `profiles` array. The plan's `status` (`active`, `suspended` or `deleted`) applies to every profile in that plan; profiles have no status of their own. To count profiles, add up the lengths of the `profiles` arrays across all plans.  To add a profile to a plan, use the create profile endpoint with the plan's `resource_id`; to rename one, use the rename profile endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);

try {
    $result = $apiInstance->listProfilesV1();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->listProfilesV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Hostinger\Model\ReachV1ProfilesProfileResource[]**](../Model/ReachV1ProfilesProfileResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renameProfileV1()`

```php
renameProfileV1($profileUuid, $reachV1ProfilesUpdateRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Rename profile

Rename a profile (workspace).  Take `profileUuid` from the list profiles endpoint. The name is only a label shown to the customer: it does not change the profile's sending domain, brand details, connected sites, store or contacts. To change the brand details use the update profile settings endpoint. Fails with not found when the profile is not the customer's.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$reachV1ProfilesUpdateRequest = new \Hostinger\Model\ReachV1ProfilesUpdateRequest(); // \Hostinger\Model\ReachV1ProfilesUpdateRequest

try {
    $result = $apiInstance->renameProfileV1($profileUuid, $reachV1ProfilesUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->renameProfileV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **reachV1ProfilesUpdateRequest** | [**\Hostinger\Model\ReachV1ProfilesUpdateRequest**](../Model/ReachV1ProfilesUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateProfileSettingsV1()`

```php
updateProfileSettingsV1($profileUuid, $reachV1ProfilesSettingsUpdateRequest): \Hostinger\Model\ReachV1ProfilesSettingsSettingsResource
```

Update profile settings

Change the profile's default sender and brand details.  Send only the fields to change: every omitted field keeps its value, and `null` or an empty string clears a text field. The default sender is what campaigns created afterwards start from; existing campaigns keep their own sender. `sender_email` is only the part before the `@`, because Reach combines it with the profile's connected sending domain, so an address outside that domain cannot be set. Connecting a sending domain is a separate endpoint and a connected domain cannot be changed here. Returns the settings after the change.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$reachV1ProfilesSettingsUpdateRequest = new \Hostinger\Model\ReachV1ProfilesSettingsUpdateRequest(); // \Hostinger\Model\ReachV1ProfilesSettingsUpdateRequest

try {
    $result = $apiInstance->updateProfileSettingsV1($profileUuid, $reachV1ProfilesSettingsUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->updateProfileSettingsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **reachV1ProfilesSettingsUpdateRequest** | [**\Hostinger\Model\ReachV1ProfilesSettingsUpdateRequest**](../Model/ReachV1ProfilesSettingsUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesSettingsSettingsResource**](../Model/ReachV1ProfilesSettingsSettingsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSendingDomainV1()`

```php
updateSendingDomainV1($profileUuid, $reachV1ProfilesDomainsUpdateRequest): \Hostinger\Model\ReachV1ProfilesDomainsSendingDomainResource
```

Update sending domain

Change which host campaigns are sent from, within the domain already connected to the profile.  `domain` must be the connected domain itself or one of its subdomains, for example from `example.com` to `mail.example.com`, or back. Sending the current value changes nothing. It cannot switch to a different domain: disconnect the domain, then connect the new one.  The change applies at once to everything that sends: the sender address of draft and scheduled campaigns, and of published automation and double opt-in emails, moves onto the new host in the background, keeping the part before the `@`, and new DNS records are set up for it. Until the customer adds the records the new host needs, scheduled campaigns and running automations can fail the sending checks. Confirm the new host with the customer before calling, then check the DNS status endpoint for the records to add. Calling it again with the previous host moves everything back.  Returns `422` when no domain is connected (`DOMAIN_NOT_FOUND`), the connected domain is not active (`DOMAIN_BLOCKED`), the new host is already connected elsewhere (`DOMAIN_ALREADY_EXISTS`), or it is outside the connected domain.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachProfilesApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$reachV1ProfilesDomainsUpdateRequest = new \Hostinger\Model\ReachV1ProfilesDomainsUpdateRequest(); // \Hostinger\Model\ReachV1ProfilesDomainsUpdateRequest

try {
    $result = $apiInstance->updateSendingDomainV1($profileUuid, $reachV1ProfilesDomainsUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachProfilesApi->updateSendingDomainV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **reachV1ProfilesDomainsUpdateRequest** | [**\Hostinger\Model\ReachV1ProfilesDomainsUpdateRequest**](../Model/ReachV1ProfilesDomainsUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\ReachV1ProfilesDomainsSendingDomainResource**](../Model/ReachV1ProfilesDomainsSendingDomainResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
