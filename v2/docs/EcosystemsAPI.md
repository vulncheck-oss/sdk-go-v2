# \EcosystemsAPI

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BrowsePackages**](EcosystemsAPI.md#BrowsePackages) | **Get** /package-intel/v1/ecosystems/{eco}/packages | Walk one ecosystem&#39;s dataset, the stored documents raw
[**GetEcosystem**](EcosystemsAPI.md#GetEcosystem) | **Get** /package-intel/v1/ecosystems/{eco} | One ecosystem in full
[**GetEcosystemBackup**](EcosystemsAPI.md#GetEcosystemBackup) | **Get** /package-intel/v1/ecosystems/{eco}/backup | The signed offline copy of one dataset
[**ListEcosystems**](EcosystemsAPI.md#ListEcosystems) | **Get** /package-intel/v1/ecosystems | List covered ecosystems with their features and freshness



## BrowsePackages

> BrowsePageResponse BrowsePackages(ctx, eco).Cursor(cursor).Limit(limit).Name(name).Namespace(namespace).Cve(cve).Release(release).Arch(arch).UpdatedSince(updatedSince).Execute()

Walk one ecosystem's dataset, the stored documents raw



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/vulncheck-oss/sdk-go-v2/v2"
)

func main() {
	eco := "eco_example" // string | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (`almalinux`, `rhel`, `opensuse`, `cbl-mariner`, …), which resolves to the id. See `EcosystemId`; an unknown one is a `422` naming it, not a `400`.
	cursor := "cursor_example" // string | Opaque cursor from `_meta.next_cursor`. (optional)
	limit := int32(56) // int32 |  (optional) (default to 100)
	name := "name_example" // string | Exact package name after canonicalization. (optional)
	namespace := "namespace_example" // string | Exact package namespace (Maven group, npm scope, Go module host path). Language ecosystems only. (optional)
	cve := "cve_example" // string | Only records associated with this CVE. (optional)
	release := "release_example" // string | A distro release, spelled as `GET /ecosystems/{eco}` lists it in `releases[].id` and as `ecosystem_detail.release` returns it: the number (`12`, `9`, `22.04`, `3.20`), `leap-15.6` for openSUSE Leap, `rolling` for a rolling distro. Codenames (`bookworm`) and dist tags (`el9`) are not releases; a value the ecosystem does not list is a `400` naming the accepted ones, never an empty page. On `/packages` it overrides the purl's `distro=` qualifier and version tail. (optional)
	arch := "arch_example" // string | Narrow `artifacts[]` to one architecture. (optional)
	updatedSince := time.Now() // time.Time | Only records updated at or after this time. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EcosystemsAPI.BrowsePackages(context.Background(), eco).Cursor(cursor).Limit(limit).Name(name).Namespace(namespace).Cve(cve).Release(release).Arch(arch).UpdatedSince(updatedSince).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EcosystemsAPI.BrowsePackages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BrowsePackages`: BrowsePageResponse
	fmt.Fprintf(os.Stdout, "Response from `EcosystemsAPI.BrowsePackages`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**eco** | **string** | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (&#x60;almalinux&#x60;, &#x60;rhel&#x60;, &#x60;opensuse&#x60;, &#x60;cbl-mariner&#x60;, …), which resolves to the id. See &#x60;EcosystemId&#x60;; an unknown one is a &#x60;422&#x60; naming it, not a &#x60;400&#x60;. | 

### Other Parameters

Other parameters are passed through a pointer to a apiBrowsePackagesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **cursor** | **string** | Opaque cursor from &#x60;_meta.next_cursor&#x60;. | 
 **limit** | **int32** |  | [default to 100]
 **name** | **string** | Exact package name after canonicalization. | 
 **namespace** | **string** | Exact package namespace (Maven group, npm scope, Go module host path). Language ecosystems only. | 
 **cve** | **string** | Only records associated with this CVE. | 
 **release** | **string** | A distro release, spelled as &#x60;GET /ecosystems/{eco}&#x60; lists it in &#x60;releases[].id&#x60; and as &#x60;ecosystem_detail.release&#x60; returns it: the number (&#x60;12&#x60;, &#x60;9&#x60;, &#x60;22.04&#x60;, &#x60;3.20&#x60;), &#x60;leap-15.6&#x60; for openSUSE Leap, &#x60;rolling&#x60; for a rolling distro. Codenames (&#x60;bookworm&#x60;) and dist tags (&#x60;el9&#x60;) are not releases; a value the ecosystem does not list is a &#x60;400&#x60; naming the accepted ones, never an empty page. On &#x60;/packages&#x60; it overrides the purl&#39;s &#x60;distro&#x3D;&#x60; qualifier and version tail. | 
 **arch** | **string** | Narrow &#x60;artifacts[]&#x60; to one architecture. | 
 **updatedSince** | **time.Time** | Only records updated at or after this time. | 

### Return type

[**BrowsePageResponse**](BrowsePageResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetEcosystem

> GetEcosystem200Response GetEcosystem(ctx, eco).Execute()

One ecosystem in full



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
	eco := "eco_example" // string | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (`almalinux`, `rhel`, `opensuse`, `cbl-mariner`, …), which resolves to the id. See `EcosystemId`; an unknown one is a `422` naming it, not a `400`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EcosystemsAPI.GetEcosystem(context.Background(), eco).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EcosystemsAPI.GetEcosystem``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetEcosystem`: GetEcosystem200Response
	fmt.Fprintf(os.Stdout, "Response from `EcosystemsAPI.GetEcosystem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**eco** | **string** | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (&#x60;almalinux&#x60;, &#x60;rhel&#x60;, &#x60;opensuse&#x60;, &#x60;cbl-mariner&#x60;, …), which resolves to the id. See &#x60;EcosystemId&#x60;; an unknown one is a &#x60;422&#x60; naming it, not a &#x60;400&#x60;. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetEcosystemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetEcosystem200Response**](GetEcosystem200Response.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetEcosystemBackup

> BackupResponse GetEcosystemBackup(ctx, eco).Execute()

The signed offline copy of one dataset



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
	eco := "eco_example" // string | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (`almalinux`, `rhel`, `opensuse`, `cbl-mariner`, …), which resolves to the id. See `EcosystemId`; an unknown one is a `422` naming it, not a `400`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EcosystemsAPI.GetEcosystemBackup(context.Background(), eco).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EcosystemsAPI.GetEcosystemBackup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetEcosystemBackup`: BackupResponse
	fmt.Fprintf(os.Stdout, "Response from `EcosystemsAPI.GetEcosystemBackup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**eco** | **string** | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (&#x60;almalinux&#x60;, &#x60;rhel&#x60;, &#x60;opensuse&#x60;, &#x60;cbl-mariner&#x60;, …), which resolves to the id. See &#x60;EcosystemId&#x60;; an unknown one is a &#x60;422&#x60; naming it, not a &#x60;400&#x60;. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetEcosystemBackupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**BackupResponse**](BackupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListEcosystems

> ListEcosystems200Response ListEcosystems(ctx).Kind(kind).Execute()

List covered ecosystems with their features and freshness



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
	kind := openapiclient.EcosystemKind("language") // EcosystemKind |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EcosystemsAPI.ListEcosystems(context.Background()).Kind(kind).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EcosystemsAPI.ListEcosystems``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListEcosystems`: ListEcosystems200Response
	fmt.Fprintf(os.Stdout, "Response from `EcosystemsAPI.ListEcosystems`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListEcosystemsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | [**EcosystemKind**](EcosystemKind.md) |  | 

### Return type

[**ListEcosystems200Response**](ListEcosystems200Response.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

