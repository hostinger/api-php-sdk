# Hostinger\ReachAutomationsApi

All URIs are relative to https://developers.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addAutomationStepV1()**](ReachAutomationsApi.md#addAutomationStepV1) | **POST** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps | Add automation step |
| [**changeAutomationStatusV1()**](ReachAutomationsApi.md#changeAutomationStatusV1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/status | Change automation status |
| [**createAutomationV1()**](ReachAutomationsApi.md#createAutomationV1) | **POST** /api/reach/v1/profiles/{profileUuid}/automations | Create automation |
| [**deleteAutomationStepV1()**](ReachAutomationsApi.md#deleteAutomationStepV1) | **DELETE** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps/{stepUuid} | Delete automation step |
| [**getAutomationDetailsV1()**](ReachAutomationsApi.md#getAutomationDetailsV1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid} | Get automation details |
| [**listAutomationStepsV1()**](ReachAutomationsApi.md#listAutomationStepsV1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps | List automation steps |
| [**listAutomationsV1()**](ReachAutomationsApi.md#listAutomationsV1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations | List automations |
| [**updateAutomationStepV1()**](ReachAutomationsApi.md#updateAutomationStepV1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps/{stepUuid} | Update automation step |


## `addAutomationStepV1()`

```php
addAutomationStepV1($profileUuid, $automationUuid, $reachV1AutomationsStepsStoreRequest): \Hostinger\Model\ReachV1AutomationsStepsAutomationStepResource
```

Add automation step

Add a step to the workflow of an automation and get the new step back.  Start an empty workflow with its `trigger` step, sent without `parent_uuid`; an automation has one trigger, so a second one is refused with 422 (change it with the update automation step operation). Attach each following step to the step it follows with `parent_uuid`, the `uuid` returned for that step; after a `decision` step also send `branch`, otherwise 422. Steps can only be added while the automation is not `active`, otherwise the request is refused with 409: pause it first with the change automation status operation, make the changes, then set it back to `active`. A `type` and `value` that do not belong together are refused with 422.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$automationUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Automation uuid parameter
$reachV1AutomationsStepsStoreRequest = new \Hostinger\Model\ReachV1AutomationsStepsStoreRequest(); // \Hostinger\Model\ReachV1AutomationsStepsStoreRequest

try {
    $result = $apiInstance->addAutomationStepV1($profileUuid, $automationUuid, $reachV1AutomationsStepsStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->addAutomationStepV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **automationUuid** | **string**| Automation uuid parameter | |
| **reachV1AutomationsStepsStoreRequest** | [**\Hostinger\Model\ReachV1AutomationsStepsStoreRequest**](../Model/ReachV1AutomationsStepsStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\ReachV1AutomationsStepsAutomationStepResource**](../Model/ReachV1AutomationsStepsAutomationStepResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `changeAutomationStatusV1()`

```php
changeAutomationStatusV1($profileUuid, $automationUuid, $reachV1AutomationsUpdateStatusRequest): \Hostinger\Model\CommonSuccessEmptyResource
```

Change automation status

Turn an automation on, pause it, or move it back to draft.  Setting `active` starts sending real email to every contact who hits the trigger from then on, counted against the plan's email limits, and email already sent cannot be taken back. Confirm with the user before turning an automation on. Contacts who matched before activation are not added. Activation needs a connected sending domain, a trigger step and a sender email and template on every `send_email` step, otherwise it is refused with 422 naming what is missing. Pausing is undone by setting `active` again. Steps can only be added, edited or deleted while the automation is not `active`: pause it, change the steps, then set `active` again. Plans without automation activation get 402 for every status, pausing included. Get the automation afterwards to read its new status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$automationUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Automation uuid parameter
$reachV1AutomationsUpdateStatusRequest = new \Hostinger\Model\ReachV1AutomationsUpdateStatusRequest(); // \Hostinger\Model\ReachV1AutomationsUpdateStatusRequest

try {
    $result = $apiInstance->changeAutomationStatusV1($profileUuid, $automationUuid, $reachV1AutomationsUpdateStatusRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->changeAutomationStatusV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **automationUuid** | **string**| Automation uuid parameter | |
| **reachV1AutomationsUpdateStatusRequest** | [**\Hostinger\Model\ReachV1AutomationsUpdateStatusRequest**](../Model/ReachV1AutomationsUpdateStatusRequest.md)|  | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAutomationV1()`

```php
createAutomationV1($profileUuid, $reachV1AutomationsStoreRequest): \Hostinger\Model\ReachV1AutomationsAutomationResource
```

Create automation

Create an automation in a profile. It is saved as a `draft`, so it sends nothing.  Every `type` other than `custom` comes with its whole workflow built from a template (for example `welcome` is a new-contact trigger followed by one email): list its steps, set each email step's sender, template and subject with the update automation step operation, then turn it on with the change automation status operation. A `custom` automation starts with no steps: add them with the add automation step operation, the trigger first. `ecommerce_*` types return 404 when the profile has no connected store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$reachV1AutomationsStoreRequest = new \Hostinger\Model\ReachV1AutomationsStoreRequest(); // \Hostinger\Model\ReachV1AutomationsStoreRequest

try {
    $result = $apiInstance->createAutomationV1($profileUuid, $reachV1AutomationsStoreRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->createAutomationV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **reachV1AutomationsStoreRequest** | [**\Hostinger\Model\ReachV1AutomationsStoreRequest**](../Model/ReachV1AutomationsStoreRequest.md)|  | |

### Return type

[**\Hostinger\Model\ReachV1AutomationsAutomationResource**](../Model/ReachV1AutomationsAutomationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAutomationStepV1()`

```php
deleteAutomationStepV1($profileUuid, $automationUuid, $stepUuid): \Hostinger\Model\CommonSuccessEmptyResource
```

Delete automation step

Permanently delete one step from the workflow of an automation. This cannot be undone, so confirm with the user first.  Deleting a `decision` step also deletes every step in both of its branches, and the step that followed the deleted one is attached to its parent. Steps can only be deleted while the automation is not `active`, otherwise the request is refused with 409: pause it first with the change automation status operation, make the changes, then set it back to `active`. The trigger step cannot be deleted (422): change it with the update automation step operation instead.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$automationUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Automation uuid parameter
$stepUuid = 2080cc86-e026-4f7b-9598-d4132f8c7c2f; // string | Automation step uuid parameter. List the automation steps to find it.

try {
    $result = $apiInstance->deleteAutomationStepV1($profileUuid, $automationUuid, $stepUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->deleteAutomationStepV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **automationUuid** | **string**| Automation uuid parameter | |
| **stepUuid** | **string**| Automation step uuid parameter. List the automation steps to find it. | |

### Return type

[**\Hostinger\Model\CommonSuccessEmptyResource**](../Model/CommonSuccessEmptyResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAutomationDetailsV1()`

```php
getAutomationDetailsV1($profileUuid, $automationUuid): \Hostinger\Model\ReachV1AutomationsAutomationResource
```

Get automation details

Get a single automation with the counts of contacts that entered it, are moving through it, finished it or failed on the way.  This describes the automation itself. To see the workflow it runs, use the steps endpoint. To turn it on or pause it, use the change automation status operation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$automationUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Automation uuid parameter

try {
    $result = $apiInstance->getAutomationDetailsV1($profileUuid, $automationUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->getAutomationDetailsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **automationUuid** | **string**| Automation uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1AutomationsAutomationResource**](../Model/ReachV1AutomationsAutomationResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAutomationStepsV1()`

```php
listAutomationStepsV1($profileUuid, $automationUuid): \Hostinger\Model\ReachV1AutomationsStepsAutomationStepResource[]
```

List automation steps

Get the workflow of an automation as a flat list of steps.  The steps form a tree rather than a straight line: follow `parent_uuid` to reconstruct the branches, and use `step_order` to order the steps that share a parent. An automation with no steps yet returns an empty list. Change the workflow with the add, update and delete automation step operations.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$automationUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Automation uuid parameter

try {
    $result = $apiInstance->listAutomationStepsV1($profileUuid, $automationUuid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->listAutomationStepsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **automationUuid** | **string**| Automation uuid parameter | |

### Return type

[**\Hostinger\Model\ReachV1AutomationsStepsAutomationStepResource[]**](../Model/ReachV1AutomationsStepsAutomationStepResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAutomationsV1()`

```php
listAutomationsV1($profileUuid, $status, $sortDirection, $page, $perPage): \Hostinger\Model\ReachListAutomationsV1200Response
```

List automations

Get a paginated list of the automations in a profile.  Every automation comes with the counts of contacts that entered it, are moving through it, finished it or failed on the way. Those counts describe the contact journey and are not email engagement metrics - for opens, clicks and unsubscribes use the campaign statistics endpoint instead.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$status = active; // string | Filter automations by status.  There is no `completed` status. An automation that has finished for every contact still reports `active`.
$sortDirection = desc; // string | Order automations by creation date. Newest first unless set to `asc`.
$page = 1; // int | Page number
$perPage = 25; // int | Number of items per page

try {
    $result = $apiInstance->listAutomationsV1($profileUuid, $status, $sortDirection, $page, $perPage);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->listAutomationsV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **status** | **string**| Filter automations by status.  There is no &#x60;completed&#x60; status. An automation that has finished for every contact still reports &#x60;active&#x60;. | [optional] |
| **sortDirection** | **string**| Order automations by creation date. Newest first unless set to &#x60;asc&#x60;. | [optional] |
| **page** | **int**| Page number | [optional] |
| **perPage** | **int**| Number of items per page | [optional] [default to 25] |

### Return type

[**\Hostinger\Model\ReachListAutomationsV1200Response**](../Model/ReachListAutomationsV1200Response.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAutomationStepV1()`

```php
updateAutomationStepV1($profileUuid, $automationUuid, $stepUuid, $reachV1AutomationsStepsUpdateRequest): \Hostinger\Model\ReachV1AutomationsStepsAutomationStepResource
```

Update automation step

Change the value or configuration of one step and get the updated step back.  `step_config` is merged into the current configuration, so send only the keys to change. A `decision` step keeps `yes_uuid` and `no_uuid` unless sent; a new `condition_type`, or a `preset`, replaces its conditions, `campaign_uuid` and `step_uuid` replace each other, and `email_engagement` resets `logic` to `and` unless sent. Changing `value` must keep the step type (a trigger stays a trigger, otherwise 422) and replaces the whole configuration; a step cannot become a `send_email` step this way (422), so delete it and add a new one. For a `send_email` step you usually set `step_config.params.sender_email`, `template_uuid`, `subject` and `sender_name`; the step always edits its own email, so a `campaign_uuid` is ignored. Steps can only be edited while the automation is not `active`, otherwise the request is refused with 409: pause it first with the change automation status operation, make the changes, then set it back to `active`. The step stays where it is in the workflow: to move it, delete it and add it again.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: apiToken
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\ReachAutomationsApi(config: $config);
$profileUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Profile uuid parameter
$automationUuid = 550e8400-e09b-41d4-a716-400055000000; // string | Automation uuid parameter
$stepUuid = 2080cc86-e026-4f7b-9598-d4132f8c7c2f; // string | Automation step uuid parameter. List the automation steps to find it.
$reachV1AutomationsStepsUpdateRequest = new \Hostinger\Model\ReachV1AutomationsStepsUpdateRequest(); // \Hostinger\Model\ReachV1AutomationsStepsUpdateRequest

try {
    $result = $apiInstance->updateAutomationStepV1($profileUuid, $automationUuid, $stepUuid, $reachV1AutomationsStepsUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReachAutomationsApi->updateAutomationStepV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **profileUuid** | **string**| Profile uuid parameter | |
| **automationUuid** | **string**| Automation uuid parameter | |
| **stepUuid** | **string**| Automation step uuid parameter. List the automation steps to find it. | |
| **reachV1AutomationsStepsUpdateRequest** | [**\Hostinger\Model\ReachV1AutomationsStepsUpdateRequest**](../Model/ReachV1AutomationsStepsUpdateRequest.md)|  | |

### Return type

[**\Hostinger\Model\ReachV1AutomationsStepsAutomationStepResource**](../Model/ReachV1AutomationsStepsAutomationStepResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
