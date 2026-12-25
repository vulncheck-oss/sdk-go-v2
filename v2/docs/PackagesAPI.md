# \PackagesAPI

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BatchPackages**](PackagesAPI.md#BatchPackages) | **Post** /package-intel/v1/packages/batch | Up to 100 purls in one request
[**GetPackage**](PackagesAPI.md#GetPackage) | **Get** /package-intel/v1/packages | One package version by purl or by artifact checksum



## BatchPackages

> PackageBatchResponse BatchPackages(ctx).PackageBatchRequest(packageBatchRequest).Execute()

Up to 100 purls in one request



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
	packageBatchRequest := *openapiclient.NewPackageBatchRequest() // PackageBatchRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PackagesAPI.BatchPackages(context.Background()).PackageBatchRequest(packageBatchRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PackagesAPI.BatchPackages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BatchPackages`: PackageBatchResponse
	fmt.Fprintf(os.Stdout, "Response from `PackagesAPI.BatchPackages`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBatchPackagesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **packageBatchRequest** | [**PackageBatchRequest**](PackageBatchRequest.md) |  | 

### Return type

[**PackageBatchResponse**](PackageBatchResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPackage

> PackageLookupResponse GetPackage(ctx).Purl(purl).Hash(hash).Algorithm(algorithm).Release(release).Arch(arch).PackageType(packageType).Status(status).Entitlements(entitlements).Execute()

One package version by purl or by artifact checksum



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
	purl := "purl_example" // string | A versioned Package URL. Canonicalized before matching; the canonical form is echoed in `_meta.query`. Two qualifiers are read on a distro purl, `distro=` (the release, spelled `<distro>-<number>` as `debian-12` or `rhel-9.2`; a codename names no release. A version that carries a release tail, `~deb12u1`, `.el9`, `.fc35`, is placed by the tail, so a `distro=` naming another release, or none, is ignored and listed in `_meta.query.ignored_qualifiers`; the conformance table says when the qualifier is needed) and `upstream=` (the source package a binary was built from). On an rpm purl `epoch=` is read too and folded into the compared version (`epoch=1` on `3.0.7-27.el9` compares as `1:3.0.7-27.el9`; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in `_meta.query.ignored_qualifiers`. (optional)
	hash := "hash_example" // string | A hex digest. Algorithm inferred from length unless `algorithm` is given. Case-insensitive. (optional)
	algorithm := openapiclient.HashAlgorithm("md5") // HashAlgorithm | Override the length-based inference; must fit the digest's length, else `400`. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. (optional)
	release := "release_example" // string | A distro release, spelled as `GET /ecosystems/{eco}` lists it in `releases[].id` and as `ecosystem_detail.release` returns it: the number (`12`, `9`, `22.04`, `3.20`), `leap-15.6` for openSUSE Leap, `rolling` for a rolling distro. Codenames (`bookworm`) and dist tags (`el9`) are not releases; a value the ecosystem does not list is a `400` naming the accepted ones, never an empty page. On `/packages` it overrides the purl's `distro=` qualifier and version tail. (optional)
	arch := "arch_example" // string | Narrow `artifacts[]` to one architecture. (optional)
	packageType := "packageType_example" // string | Resolve the purl as a source or a binary package name when the ecosystem distinguishes them (Debian source versus Rocky binary). (optional)
	status := []openapiclient.StatusFilter{openapiclient.StatusFilter("affected")} // []StatusFilter | The statuses to include in `vulnerabilities[]` (see `VulnerabilityStatus`), sent as one comma-separated value (`status=affected,fixed`); `affected` and `under_investigation` by default; `fixed` for the CVEs a fix at or below this version resolves (a distro statement; a language row is always `affected`); `all` for everything. Any other value is a `400`. (optional)
	entitlements := []string{"Inner_example"} // []string | The paid channels the caller can install from, sent as one comma-separated value (`entitlements=ubuntu-pro,freexian-elts`): a product (`ubuntu-pro`, every channel under it) or a channel id (`ubuntu-pro:esm-infra`, `ubuntu-pro:esm-apps`, `freexian-elts`), as `remediations[].entitlement` spells them; their fixes then count toward `fixed_version` and `upgrade[]`. The channel ids an ecosystem sells are `entitlements[]` on its `GET /ecosystems/{eco}` row; a product is the part before the colon. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PackagesAPI.GetPackage(context.Background()).Purl(purl).Hash(hash).Algorithm(algorithm).Release(release).Arch(arch).PackageType(packageType).Status(status).Entitlements(entitlements).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PackagesAPI.GetPackage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPackage`: PackageLookupResponse
	fmt.Fprintf(os.Stdout, "Response from `PackagesAPI.GetPackage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetPackageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **purl** | **string** | A versioned Package URL. Canonicalized before matching; the canonical form is echoed in &#x60;_meta.query&#x60;. Two qualifiers are read on a distro purl, &#x60;distro&#x3D;&#x60; (the release, spelled &#x60;&lt;distro&gt;-&lt;number&gt;&#x60; as &#x60;debian-12&#x60; or &#x60;rhel-9.2&#x60;; a codename names no release. A version that carries a release tail, &#x60;~deb12u1&#x60;, &#x60;.el9&#x60;, &#x60;.fc35&#x60;, is placed by the tail, so a &#x60;distro&#x3D;&#x60; naming another release, or none, is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;; the conformance table says when the qualifier is needed) and &#x60;upstream&#x3D;&#x60; (the source package a binary was built from). On an rpm purl &#x60;epoch&#x3D;&#x60; is read too and folded into the compared version (&#x60;epoch&#x3D;1&#x60; on &#x60;3.0.7-27.el9&#x60; compares as &#x60;1:3.0.7-27.el9&#x60;; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;. | 
 **hash** | **string** | A hex digest. Algorithm inferred from length unless &#x60;algorithm&#x60; is given. Case-insensitive. | 
 **algorithm** | [**HashAlgorithm**](HashAlgorithm.md) | Override the length-based inference; must fit the digest&#39;s length, else &#x60;400&#x60;. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. | 
 **release** | **string** | A distro release, spelled as &#x60;GET /ecosystems/{eco}&#x60; lists it in &#x60;releases[].id&#x60; and as &#x60;ecosystem_detail.release&#x60; returns it: the number (&#x60;12&#x60;, &#x60;9&#x60;, &#x60;22.04&#x60;, &#x60;3.20&#x60;), &#x60;leap-15.6&#x60; for openSUSE Leap, &#x60;rolling&#x60; for a rolling distro. Codenames (&#x60;bookworm&#x60;) and dist tags (&#x60;el9&#x60;) are not releases; a value the ecosystem does not list is a &#x60;400&#x60; naming the accepted ones, never an empty page. On &#x60;/packages&#x60; it overrides the purl&#39;s &#x60;distro&#x3D;&#x60; qualifier and version tail. | 
 **arch** | **string** | Narrow &#x60;artifacts[]&#x60; to one architecture. | 
 **packageType** | **string** | Resolve the purl as a source or a binary package name when the ecosystem distinguishes them (Debian source versus Rocky binary). | 
 **status** | [**[]StatusFilter**](StatusFilter.md) | The statuses to include in &#x60;vulnerabilities[]&#x60; (see &#x60;VulnerabilityStatus&#x60;), sent as one comma-separated value (&#x60;status&#x3D;affected,fixed&#x60;); &#x60;affected&#x60; and &#x60;under_investigation&#x60; by default; &#x60;fixed&#x60; for the CVEs a fix at or below this version resolves (a distro statement; a language row is always &#x60;affected&#x60;); &#x60;all&#x60; for everything. Any other value is a &#x60;400&#x60;. | 
 **entitlements** | **[]string** | The paid channels the caller can install from, sent as one comma-separated value (&#x60;entitlements&#x3D;ubuntu-pro,freexian-elts&#x60;): a product (&#x60;ubuntu-pro&#x60;, every channel under it) or a channel id (&#x60;ubuntu-pro:esm-infra&#x60;, &#x60;ubuntu-pro:esm-apps&#x60;, &#x60;freexian-elts&#x60;), as &#x60;remediations[].entitlement&#x60; spells them; their fixes then count toward &#x60;fixed_version&#x60; and &#x60;upgrade[]&#x60;. The channel ids an ecosystem sells are &#x60;entitlements[]&#x60; on its &#x60;GET /ecosystems/{eco}&#x60; row; a product is the part before the colon. | 

### Return type

[**PackageLookupResponse**](PackageLookupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

