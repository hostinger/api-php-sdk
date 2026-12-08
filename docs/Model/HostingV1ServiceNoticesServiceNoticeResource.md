# # HostingV1ServiceNoticesServiceNoticeResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | &#x60;recaptcha&#x60;: visitors must pass a check before the website opens. &#x60;temporary_block&#x60;: requests are answered with HTTP 408 for a while. &#x60;ip_drop&#x60;: traffic to the server IP is dropped. &#x60;suspension&#x60;: the website (scope &#x60;vhost&#x60;) or the whole plan (scope &#x60;order&#x60;) is suspended. &#x60;database_restriction&#x60;: the database&#39;s users cannot connect to it for a while. |
**reason** | **string** | Latest reason given for it; null when none was given, and for suspensions |
**note** | **string** | Message from Hostinger about it, in plain text: the latest note given with a restriction, or the explanation of a suspension&#39;s reason, which can still hold a placeholder Hostinger has no value for, such as [mailbox]. Null when there is none |
**orderId** | **int** | Order the notice belongs to |
**scope** | **string** | What it applies to: &#x60;order&#x60; (the whole plan, every hosting account on it), &#x60;account&#x60; (one hosting account, see &#x60;username&#x60;), &#x60;vhost&#x60; (one website, see &#x60;domain&#x60;), &#x60;path&#x60; (one path of a website, see &#x60;domain&#x60; and &#x60;path&#x60;), &#x60;ip&#x60; (the server IP, see &#x60;ip&#x60;) or &#x60;database&#x60; (one database, see &#x60;database&#x60;). |
**username** | **string** | Hosting account when scope is &#x60;account&#x60;; null otherwise |
**domain** | **string** | Website when scope is &#x60;vhost&#x60; or &#x60;path&#x60;; null otherwise, and when the website was deleted |
**path** | **string** | Path of the website when scope is &#x60;path&#x60;; null otherwise |
**ip** | **string** | Server IP whose traffic is dropped when scope is &#x60;ip&#x60;; null otherwise |
**database** | **string** | Database when scope is &#x60;database&#x60;; null otherwise |
**startedAt** | **\DateTime** | When it started |
**expiresAt** | **\DateTime** | When it ends by itself; null when it lasts until it is ended |
**endedAt** | **\DateTime** | When it was ended before it ran out; null otherwise |
**isInEffect** | **bool** | Whether it applies right now |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
