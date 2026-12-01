# # HostingV1NodeJsStartBuildRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodeVersion** | **int** | Node.js version |
**appType** | **string** | Node.js application type |
**rootDirectory** | **string** | Application root directory (where package.json is located) relative to public_html |
**outputDirectory** | **string** | Build output directory relative to the root directory |
**buildScript** | **string** | Build script that will be ran to build the application |
**entryFile** | **string** | The main entry point file for the application |
**packageManager** | **string** | Package manager |
**runtime** | **string** | JavaScript runtime that runs the application. Install and build steps still use Node.js. Omit it to keep the runtime stored in the build settings (node when none are stored). |
**sourceType** | **string** | Where the files come from: &#x60;archive&#x60; (an uploaded archive on the website) or &#x60;git&#x60; (a branch of a repository reachable through a Git installation). |
**sourceOptions** | [**\Hostinger\Model\HostingV1NodeJsStartBuildRequestSourceOptions**](HostingV1NodeJsStartBuildRequestSourceOptions.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
