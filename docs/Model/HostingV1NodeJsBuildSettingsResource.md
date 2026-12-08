# # HostingV1NodeJsBuildSettingsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**appType** | **string** | Node.js application type |
**nodeVersion** | **int** | Node.js version |
**rootDirectory** | **string** | Application root directory |
**outputDirectory** | **string** | Build output directory |
**buildScript** | **string** | The npm script to run to build the application |
**entryFile** | **string** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can&#39;t reliably run TypeScript. |
**packageManager** | **string** | Package manager |
**runtime** | **string** | JavaScript runtime detected for the application |
**availableScripts** | **string[]** | The scripts configured in the package.json file |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
