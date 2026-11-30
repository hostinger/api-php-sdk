# # WordPressV1ContentGenerationResourceResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**images** | [**\Hostinger\Model\WordPressV1ContentGeneratedImageResource[]**](WordPressV1ContentGeneratedImageResource.md) | Generated images, each available at a temporary URL |
**expiresAt** | **\DateTime** | Time after which the image URLs stop working. Download the images before then. |
**title** | **string** | Post title |
**content** | **string** | Post content as HTML |
**category** | **string** | Post category, &#x60;null&#x60; when none was generated |
**seoKeywords** | **string[]** | SEO keywords for the post, &#x60;null&#x60; when none were generated |
**metaDescription** | **string** | SEO meta description for the post, &#x60;null&#x60; when none was generated |
**tags** | **string[]** | WordPress tags for the post, &#x60;null&#x60; when none were generated |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
