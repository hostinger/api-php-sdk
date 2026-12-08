# # HostingV1NodeJsStoredBuildSettingsResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodeVersion** | **int** | Node.js major version used to build and run the application |
**appType** | **string** | Detected or chosen application framework |
**rootDirectory** | **string** | Application root directory (where package.json is located) relative to public_html; null means public_html itself |
**outputDirectory** | **string** | Build output directory relative to the root directory |
**buildScript** | **string** | The package.json script that builds the application |
**entryFile** | **string** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can&#39;t reliably run TypeScript. |
**packageManager** | **string** | Package manager used to install dependencies |
**runtime** | **string** | JavaScript runtime that runs the application, applied on the next build |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
