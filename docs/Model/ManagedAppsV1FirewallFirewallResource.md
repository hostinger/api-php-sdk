# # ManagedAppsV1FirewallFirewallResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Firewall ID |
**name** | **string** | Firewall name |
**isEnabled** | **bool** | While any firewall of the virtual machine is enabled, inbound traffic its rules do not allow is dropped |
**isSynced** | **bool** | &#x60;false&#x60; while rule changes of an enabled firewall are not applied yet; sync the firewalls to apply them |
**rulesCount** | **int** |  |
**rules** | [**\Hostinger\Model\ManagedAppsV1FirewallFirewallRuleResource[]**](ManagedAppsV1FirewallFirewallRuleResource.md) | Array of [&#x60;ManagedApps.V1.Firewall.FirewallRuleResource&#x60;](#model/managedappsv1firewallfirewallruleresource) |
**createdAt** | **\DateTime** |  |
**updatedAt** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
