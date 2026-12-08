# # HostingV1NodeJsBuildOptionsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodeVersion** | **int** | Node.js version |
**appType** | **string** | Node.js application type |
**rootDirectory** | **string** | Application root directory |
**outputDirectory** | **string** | Build output directory |
**buildScript** | **string** | The npm script to run to build the application |
**entryFile** | **string** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can&#39;t reliably run TypeScript. |
**packageManager** | **string** | Package manager |
**runtime** | **string** | JavaScript runtime that runs the application built by this build |
**sourceType** | **string** | Source type for the build |
**sourceOptions** | [**\Hostinger\Model\HostingV1NodeJsSourceOptionsResource**](HostingV1NodeJsSourceOptionsResource.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
