# Hostinger\MailDomainsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**verifyMailDomainOwnershipV1()**](MailDomainsApi.md#verifyMailDomainOwnershipV1) | **POST** /api/mail/v1/domains/verify-ownership | Verify mail domain ownership |


## `verifyMailDomainOwnershipV1()`

```php
verifyMailDomainOwnershipV1($mailV1SchemaVerifyDomainOwnershipRequestSchema): \Hostinger\Model\MailV1DomainsDomainOwnershipResource
```

Verify mail domain ownership

Check whether you own a domain before attaching it to a mail order, and get the DNS records that prove ownership when you do not own it yet.  A domain registered in your Hostinger account, or one whose ownership was proven before, returns `is_verified: true` and needs nothing else. For any other domain the response has `is_verified: false` together with a TXT record and a list of nameservers: add the TXT record to the domain's DNS zone, or point the domain to the nameservers, then call this endpoint again. Each call re-checks the domain. DNS changes take time to propagate, so wait about a minute between calls.  Once the domain is verified, attach it to the order with the set up order domain endpoint (`POST /api/mail/v1/orders/{orderId}/setup`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\MailDomainsApi(config: $config);
$mailV1SchemaVerifyDomainOwnershipRequestSchema = new \Hostinger\Model\MailV1SchemaVerifyDomainOwnershipRequestSchema(); // \Hostinger\Model\MailV1SchemaVerifyDomainOwnershipRequestSchema

try {
    $result = $apiInstance->verifyMailDomainOwnershipV1($mailV1SchemaVerifyDomainOwnershipRequestSchema);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MailDomainsApi->verifyMailDomainOwnershipV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **mailV1SchemaVerifyDomainOwnershipRequestSchema** | [**\Hostinger\Model\MailV1SchemaVerifyDomainOwnershipRequestSchema**](../Model/MailV1SchemaVerifyDomainOwnershipRequestSchema.md)|  | |

### Return type

[**\Hostinger\Model\MailV1DomainsDomainOwnershipResource**](../Model/MailV1DomainsDomainOwnershipResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
