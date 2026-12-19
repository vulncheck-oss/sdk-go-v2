# PackageBatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Algorithm** | Pointer to **string** | Algorithm applies to every hash (md5, sha1, sha256, sha512 or blake2b-256, as GET /packages&#39; algorithm), else each is inferred from its length. | [optional] 
**Entitlements** | Pointer to **[]string** | GET /packages&#39; entitlements parameter, applied to every purl and hash: an array of channels. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 
**Hashes** | Pointer to **[]string** | Artifact checksums, looked up as GET /packages?hash&#x3D; does, up to MaxBatchHashes. | [optional] 
**Purls** | Pointer to **[]string** | Looked up as GET /packages?purl&#x3D; does, up to MaxBatchPurls. | [optional] 
**Status** | Pointer to [**[]StatusFilter**](StatusFilter.md) | GET /packages&#39; status parameter, applied to every purl and hash: an array of statuses. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 

## Methods

### NewPackageBatchRequest

`func NewPackageBatchRequest() *PackageBatchRequest`

NewPackageBatchRequest instantiates a new PackageBatchRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPackageBatchRequestWithDefaults

`func NewPackageBatchRequestWithDefaults() *PackageBatchRequest`

NewPackageBatchRequestWithDefaults instantiates a new PackageBatchRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlgorithm

`func (o *PackageBatchRequest) GetAlgorithm() string`

GetAlgorithm returns the Algorithm field if non-nil, zero value otherwise.

### GetAlgorithmOk

`func (o *PackageBatchRequest) GetAlgorithmOk() (*string, bool)`

GetAlgorithmOk returns a tuple with the Algorithm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlgorithm

`func (o *PackageBatchRequest) SetAlgorithm(v string)`

SetAlgorithm sets Algorithm field to given value.

### HasAlgorithm

`func (o *PackageBatchRequest) HasAlgorithm() bool`

HasAlgorithm returns a boolean if a field has been set.

### GetEntitlements

`func (o *PackageBatchRequest) GetEntitlements() []string`

GetEntitlements returns the Entitlements field if non-nil, zero value otherwise.

### GetEntitlementsOk

`func (o *PackageBatchRequest) GetEntitlementsOk() (*[]string, bool)`

GetEntitlementsOk returns a tuple with the Entitlements field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntitlements

`func (o *PackageBatchRequest) SetEntitlements(v []string)`

SetEntitlements sets Entitlements field to given value.

### HasEntitlements

`func (o *PackageBatchRequest) HasEntitlements() bool`

HasEntitlements returns a boolean if a field has been set.

### GetHashes

`func (o *PackageBatchRequest) GetHashes() []string`

GetHashes returns the Hashes field if non-nil, zero value otherwise.

### GetHashesOk

`func (o *PackageBatchRequest) GetHashesOk() (*[]string, bool)`

GetHashesOk returns a tuple with the Hashes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashes

`func (o *PackageBatchRequest) SetHashes(v []string)`

SetHashes sets Hashes field to given value.

### HasHashes

`func (o *PackageBatchRequest) HasHashes() bool`

HasHashes returns a boolean if a field has been set.

### GetPurls

`func (o *PackageBatchRequest) GetPurls() []string`

GetPurls returns the Purls field if non-nil, zero value otherwise.

### GetPurlsOk

`func (o *PackageBatchRequest) GetPurlsOk() (*[]string, bool)`

GetPurlsOk returns a tuple with the Purls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurls

`func (o *PackageBatchRequest) SetPurls(v []string)`

SetPurls sets Purls field to given value.

### HasPurls

`func (o *PackageBatchRequest) HasPurls() bool`

HasPurls returns a boolean if a field has been set.

### GetStatus

`func (o *PackageBatchRequest) GetStatus() []StatusFilter`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PackageBatchRequest) GetStatusOk() (*[]StatusFilter, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PackageBatchRequest) SetStatus(v []StatusFilter)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PackageBatchRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


