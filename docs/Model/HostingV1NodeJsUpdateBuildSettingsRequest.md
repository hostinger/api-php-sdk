# # HostingV1NodeJsUpdateBuildSettingsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodeVersion** | **int** | Node.js major version |
**appType** | **string** | Node.js application framework. Set it explicitly when auto-detection picked the wrong one. |
**rootDirectory** | **string** | Application root directory (where package.json is located) relative to public_html. Omit it, or send \&quot;.\&quot;, for public_html itself. |
**outputDirectory** | **string** | Build output directory relative to the root directory |
**buildScript** | **string** | The package.json script that builds the application |
**entryFile** | **string** | The main entry point file for the application (required for express, fastify, nest, nuxt and hono app types). It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can&#39;t reliably run TypeScript. |
**packageManager** | **string** | Package manager used to install dependencies |
**runtime** | **string** | JavaScript runtime that runs the application. Install and build steps still use Node.js. Omit it to keep the stored value (node for new settings). Use bun for a TypeScript entry file. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
