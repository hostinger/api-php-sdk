# # MailV1DomainsDomainOwnershipResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** | Registrable domain the ownership check applies to. DNS records must be added to this domain. |
**isVerified** | **bool** | Whether the domain is in your account or its ownership has been proven |
**txtRecord** | [**\Hostinger\Model\MailV1DomainsDomainOwnershipTxtRecordResource**](MailV1DomainsDomainOwnershipTxtRecordResource.md) |  |
**nameservers** | **string[]** | Nameservers that prove ownership when the domain is pointed to them, as an alternative to the TXT record. Empty when the domain is verified. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
