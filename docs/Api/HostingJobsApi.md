# Hostinger\HostingJobsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getJobStatusV1()**](HostingJobsApi.md#getJobStatusV1) | **GET** /api/hosting/v1/jobs/{job_id} | Get job status |


## `getJobStatusV1()`

```php
getJobStatusV1($jobId): \Hostinger\Model\HostingV1JobsJobResource
```

Get job status

Get the status of a queued operation by its `job_id`. An endpoint that queues an operation, such as `Update WordPress core` or `Toggle maintenance mode`, returns the `job_id` in its 202 response, or in its 409 response when the same operation is already queued or running.  `status` moves from `queued` to `running`, then ends as `succeeded` or `failed`. Poll every few seconds until it is `succeeded` or `failed`. A `failed` job carries the reason in `error.message`.  The status stays available for a limited time after the operation finishes. After that, and for an unknown job ID, the endpoint returns 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\HostingJobsApi(config: $config);
$jobId = 01920f3e-7c4b-7a1e-9f3d-2b6c8e4a1d57; // string | Job ID returned when the operation was started

try {
    $result = $apiInstance->getJobStatusV1($jobId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HostingJobsApi->getJobStatusV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **string**| Job ID returned when the operation was started | |

### Return type

[**\Hostinger\Model\HostingV1JobsJobResource**](../Model/HostingV1JobsJobResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
