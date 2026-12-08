# # HostingV1NodeJsStartBuildRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodeVersion** | **int** | Node.js version |
**appType** | **string** | Node.js application type |
**rootDirectory** | **string** | Application root directory (where package.json is located) relative to public_html |
**outputDirectory** | **string** | Build output directory relative to the root directory |
**buildScript** | **string** | Build script that will be ran to build the application |
**entryFile** | **string** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can&#39;t reliably run TypeScript. |
**packageManager** | **string** | Package manager |
**runtime** | **string** | JavaScript runtime that runs the application. Install and build steps still use Node.js. Omit it to keep the runtime stored in the build settings (node when none are stored). Use bun for a TypeScript entry file. |
**sourceType** | **string** | Where the files come from: &#x60;archive&#x60; (an uploaded archive on the website) or &#x60;git&#x60; (a branch of a repository reachable through a Git installation). |
**sourceOptions** | [**\Hostinger\Model\HostingV1NodeJsStartBuildRequestSourceOptions**](HostingV1NodeJsStartBuildRequestSourceOptions.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
