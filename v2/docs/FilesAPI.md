# \FilesAPI

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BatchFiles**](FilesAPI.md#BatchFiles) | **Post** /package-intel/v1/files/batch | Up to 10,000 file hashes in one request
[**GetFiles**](FilesAPI.md#GetFiles) | **Get** /package-intel/v1/files | File records by hash, by purl, or by CVE



## BatchFiles

> FileBatchResponse BatchFiles(ctx).FileBatchRequest(fileBatchRequest).Execute()

Up to 10,000 file hashes in one request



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
	fileBatchRequest := *openapiclient.NewFileBatchRequest([]string{"Hashes_example"}) // FileBatchRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FilesAPI.BatchFiles(context.Background()).FileBatchRequest(fileBatchRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FilesAPI.BatchFiles``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BatchFiles`: FileBatchResponse
	fmt.Fprintf(os.Stdout, "Response from `FilesAPI.BatchFiles`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBatchFilesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fileBatchRequest** | [**FileBatchRequest**](FileBatchRequest.md) |  | 

### Return type

[**FileBatchResponse**](FileBatchResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetFiles

> FileLookupResponse GetFiles(ctx).Hash(hash).Algorithm(algorithm).Purl(purl).Tier(tier).Cve(cve).Ecosystem(ecosystem).Cursor(cursor).Limit(limit).Execute()

File records by hash, by purl, or by CVE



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
	hash := "hash_example" // string | A hex digest. Algorithm inferred from length unless `algorithm` is given. Case-insensitive. (optional)
	algorithm := openapiclient.HashAlgorithm("md5") // HashAlgorithm | Override the length-based inference; must fit the digest's length, else `400`. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. (optional)
	purl := "purl_example" // string | A versioned Package URL. Canonicalized before matching; the canonical form is echoed in `_meta.query`. Two qualifiers are read on a distro purl, `distro=` (the release, spelled `<distro>-<number>` as `debian-12` or `rhel-9.2`; a codename names no release. A version that carries a release tail, `~deb12u1`, `.el9`, `.fc35`, is placed by the tail, so a `distro=` naming another release, or none, is ignored and listed in `_meta.query.ignored_qualifiers`; the conformance table says when the qualifier is needed) and `upstream=` (the source package a binary was built from). On an rpm purl `epoch=` is read too and folded into the compared version (`epoch=1` on `3.0.7-27.el9` compares as `1:3.0.7-27.el9`; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in `_meta.query.ignored_qualifiers`. (optional)
	tier := []openapiclient.TierFilter{openapiclient.TierFilter("fix-commit")} // []TierFilter | The evidence tiers to read (see `TierFilter`), sent as one comma-separated value (`tier=fix-commit,version-diff`); `fix-commit` and `distro-patch` by default; `all` for every tier. `_meta.tiers` echoes what was read. (optional)
	cve := "cve_example" // string | Alone, the CVE to browse; with `hash` or `purl`, keep only the matches naming it. Case-insensitive. (optional)
	ecosystem := openapiclient.EcosystemId("cargo") // EcosystemId | Keep only the matches in this ecosystem, one of `_meta.dataset.ecosystems`; any other is a `400`. (optional)
	cursor := "cursor_example" // string | Opaque cursor from `_meta.next_cursor`. (optional)
	limit := int32(56) // int32 |  (optional) (default to 100)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FilesAPI.GetFiles(context.Background()).Hash(hash).Algorithm(algorithm).Purl(purl).Tier(tier).Cve(cve).Ecosystem(ecosystem).Cursor(cursor).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FilesAPI.GetFiles``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFiles`: FileLookupResponse
	fmt.Fprintf(os.Stdout, "Response from `FilesAPI.GetFiles`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetFilesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **string** | A hex digest. Algorithm inferred from length unless &#x60;algorithm&#x60; is given. Case-insensitive. | 
 **algorithm** | [**HashAlgorithm**](HashAlgorithm.md) | Override the length-based inference; must fit the digest&#39;s length, else &#x60;400&#x60;. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. | 
 **purl** | **string** | A versioned Package URL. Canonicalized before matching; the canonical form is echoed in &#x60;_meta.query&#x60;. Two qualifiers are read on a distro purl, &#x60;distro&#x3D;&#x60; (the release, spelled &#x60;&lt;distro&gt;-&lt;number&gt;&#x60; as &#x60;debian-12&#x60; or &#x60;rhel-9.2&#x60;; a codename names no release. A version that carries a release tail, &#x60;~deb12u1&#x60;, &#x60;.el9&#x60;, &#x60;.fc35&#x60;, is placed by the tail, so a &#x60;distro&#x3D;&#x60; naming another release, or none, is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;; the conformance table says when the qualifier is needed) and &#x60;upstream&#x3D;&#x60; (the source package a binary was built from). On an rpm purl &#x60;epoch&#x3D;&#x60; is read too and folded into the compared version (&#x60;epoch&#x3D;1&#x60; on &#x60;3.0.7-27.el9&#x60; compares as &#x60;1:3.0.7-27.el9&#x60;; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;. | 
 **tier** | [**[]TierFilter**](TierFilter.md) | The evidence tiers to read (see &#x60;TierFilter&#x60;), sent as one comma-separated value (&#x60;tier&#x3D;fix-commit,version-diff&#x60;); &#x60;fix-commit&#x60; and &#x60;distro-patch&#x60; by default; &#x60;all&#x60; for every tier. &#x60;_meta.tiers&#x60; echoes what was read. | 
 **cve** | **string** | Alone, the CVE to browse; with &#x60;hash&#x60; or &#x60;purl&#x60;, keep only the matches naming it. Case-insensitive. | 
 **ecosystem** | [**EcosystemId**](EcosystemId.md) | Keep only the matches in this ecosystem, one of &#x60;_meta.dataset.ecosystems&#x60;; any other is a &#x60;400&#x60;. | 
 **cursor** | **string** | Opaque cursor from &#x60;_meta.next_cursor&#x60;. | 
 **limit** | **int32** |  | [default to 100]

### Return type

[**FileLookupResponse**](FileLookupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

