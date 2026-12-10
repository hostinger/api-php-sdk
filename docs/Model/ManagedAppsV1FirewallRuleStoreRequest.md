# # ManagedAppsV1FirewallRuleStoreRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **string** | SSH, HTTP, HTTPS, MySQL and PostgreSQL are stored by name with their port and applied as TCP |
**port** | **string** | &#x60;any&#x60;, a port (&#x60;22&#x60;) or a range (&#x60;1000:2000&#x60;). Required for TCP and UDP; for SSH, HTTP, HTTPS, MySQL and PostgreSQL leave it out or send their port; for other protocols leave it out or send &#x60;any&#x60; |
**source** | **string** |  |
**sourceDetail** | **string** | IPv4 or IPv6 address or CIDR, required when &#x60;source&#x60; is &#x60;custom&#x60;; ICMP takes IPv4 only, ICMPv6 IPv6 only |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
