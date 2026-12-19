# \VulnerabilitiesAPI

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListVulnerabilityPackages**](VulnerabilitiesAPI.md#ListVulnerabilityPackages) | **Get** /package-intel/v1/vulnerabilities/{id}/packages | Every package a vulnerability affects, across all ecosystems



## ListVulnerabilityPackages

> ReverseLookupResponse ListVulnerabilityPackages(ctx, id).Ecosystem(ecosystem).Release(release).Status(status).Entitlements(entitlements).Binary(binary).Cursor(cursor).Limit(limit).Execute()

Every package a vulnerability affects, across all ecosystems



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/vulncheck-oss/sdk-go-v2/v2"
)

func main() {
	id := "id_example" // string | A CVE id, in either case; anything else is a `400`.
	ecosystem := []openapiclient.EcosystemId{openapiclient.EcosystemId("cargo")} // []EcosystemId | The ecosystems to search, as catalog ids (`GET /ecosystems`) sent as one comma-separated value (`ecosystem=ubuntu,debian`); every one asked for is reported in `_meta.coverage`, covered or not. Any other value is a `400`. (optional)
	release := "release_example" // string | A distro release, spelled as `GET /ecosystems/{eco}` lists it in `releases[].id` and as `ecosystem_detail.release` returns it: the number (`12`, `9`, `22.04`, `3.20`), `leap-15.6` for openSUSE Leap, `rolling` for a rolling distro. Codenames (`bookworm`) and dist tags (`el9`) are not releases; a value the ecosystem does not list is a `400` naming the accepted ones, never an empty page. On `/packages` it overrides the purl's `distro=` qualifier and version tail. (optional)
	status := []openapiclient.StatusFilter{openapiclient.StatusFilter("affected")} // []StatusFilter | The statuses to list, sent as one comma-separated value (`status=affected,fixed`); `affected` and `under_investigation` by default; `all` for everything. (optional)
	entitlements := []string{"Inner_example"} // []string | As `GET /packages`' `entitlements`, sent as one comma-separated value. (optional)
	binary := true // bool | `true` for one row per binary package instead of per source package (distros). (optional)
	cursor := "cursor_example" // string | Opaque cursor from `_meta.next_cursor`. (optional)
	limit := int32(56) // int32 |  (optional) (default to 100)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.VulnerabilitiesAPI.ListVulnerabilityPackages(context.Background(), id).Ecosystem(ecosystem).Release(release).Status(status).Entitlements(entitlements).Binary(binary).Cursor(cursor).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `VulnerabilitiesAPI.ListVulnerabilityPackages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListVulnerabilityPackages`: ReverseLookupResponse
	fmt.Fprintf(os.Stdout, "Response from `VulnerabilitiesAPI.ListVulnerabilityPackages`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | A CVE id, in either case; anything else is a &#x60;400&#x60;. | 

### Other Parameters

Other parameters are passed through a pointer to a apiListVulnerabilityPackagesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ecosystem** | [**[]EcosystemId**](EcosystemId.md) | The ecosystems to search, as catalog ids (&#x60;GET /ecosystems&#x60;) sent as one comma-separated value (&#x60;ecosystem&#x3D;ubuntu,debian&#x60;); every one asked for is reported in &#x60;_meta.coverage&#x60;, covered or not. Any other value is a &#x60;400&#x60;. | 
 **release** | **string** | A distro release, spelled as &#x60;GET /ecosystems/{eco}&#x60; lists it in &#x60;releases[].id&#x60; and as &#x60;ecosystem_detail.release&#x60; returns it: the number (&#x60;12&#x60;, &#x60;9&#x60;, &#x60;22.04&#x60;, &#x60;3.20&#x60;), &#x60;leap-15.6&#x60; for openSUSE Leap, &#x60;rolling&#x60; for a rolling distro. Codenames (&#x60;bookworm&#x60;) and dist tags (&#x60;el9&#x60;) are not releases; a value the ecosystem does not list is a &#x60;400&#x60; naming the accepted ones, never an empty page. On &#x60;/packages&#x60; it overrides the purl&#39;s &#x60;distro&#x3D;&#x60; qualifier and version tail. | 
 **status** | [**[]StatusFilter**](StatusFilter.md) | The statuses to list, sent as one comma-separated value (&#x60;status&#x3D;affected,fixed&#x60;); &#x60;affected&#x60; and &#x60;under_investigation&#x60; by default; &#x60;all&#x60; for everything. | 
 **entitlements** | **[]string** | As &#x60;GET /packages&#x60;&#39; &#x60;entitlements&#x60;, sent as one comma-separated value. | 
 **binary** | **bool** | &#x60;true&#x60; for one row per binary package instead of per source package (distros). | 
 **cursor** | **string** | Opaque cursor from &#x60;_meta.next_cursor&#x60;. | 
 **limit** | **int32** |  | [default to 100]

### Return type

[**ReverseLookupResponse**](ReverseLookupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

