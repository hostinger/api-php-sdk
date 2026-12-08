# # ManagedAppsV1MetricsMetricsPointResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **int** | Start of the interval, Unix timestamp |
**cpuUsageAvg** | **float** | Average CPU usage over the interval, in percent |
**cpuUsageMax** | **float** | Peak CPU usage over the interval, in percent |
**memoryUsedAvg** | **int** | Average used memory over the interval, in bytes |
**memoryUsedMax** | **int** | Peak used memory over the interval, in bytes |
**memoryTotal** | **int** | Total memory of the virtual machine, in bytes |
**diskUsedAvg** | **int** | Average used disk space over the interval, in bytes |
**diskUsedMax** | **int** | Peak used disk space over the interval, in bytes |
**bandwidthIn** | **int** | Bytes received over the interval |
**bandwidthOut** | **int** | Bytes sent over the interval |
**bandwidthMonthTotal** | **int** | Bytes received and sent since the first of the month (UTC) up to this point |
**cpuLimit** | **int** | CPU limit in percent, &#x60;null&#x60; without a limit |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
