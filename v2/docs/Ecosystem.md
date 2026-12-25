# Ecosystem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Entitled** | **bool** |  | 
**Entitlements** | Pointer to **[]string** | The paid channel ids this ecosystem&#39;s remediations can carry in &#x60;entitlement&#x60;, spelled as &#x60;entitlements&#x3D;&#x60; accepts them (&#x60;ubuntu-pro:esm-infra&#x60;); absent when every fix is in the free archive. | [optional] 
**Features** | [**Features**](Features.md) |  | 
**Id** | **string** |  | 
**Kind** | **string** |  | 
**LastPublished** | Pointer to **time.Time** |  | [optional] 
**PackageCount** | Pointer to **int32** | The documents in the ecosystem&#39;s index: package versions for a language, source-package range records for a distro. | [optional] 
**PurlTypes** | **[]string** |  | 
**Releases** | Pointer to [**[]Release**](Release.md) | The distro releases the range records cover; never on a language row. Absent on a distro whose repositories are per package format rather than per release (nodesource): the purl type picks the repository, the purl takes no distro&#x3D; qualifier, and release&#x3D; names nothing for it. | [optional] 

## Methods

### NewEcosystem

`func NewEcosystem(entitled bool, features Features, id string, kind string, purlTypes []string, ) *Ecosystem`

NewEcosystem instantiates a new Ecosystem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEcosystemWithDefaults

`func NewEcosystemWithDefaults() *Ecosystem`

NewEcosystemWithDefaults instantiates a new Ecosystem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEntitled

`func (o *Ecosystem) GetEntitled() bool`

GetEntitled returns the Entitled field if non-nil, zero value otherwise.

### GetEntitledOk

`func (o *Ecosystem) GetEntitledOk() (*bool, bool)`

GetEntitledOk returns a tuple with the Entitled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntitled

`func (o *Ecosystem) SetEntitled(v bool)`

SetEntitled sets Entitled field to given value.


### GetEntitlements

`func (o *Ecosystem) GetEntitlements() []string`

GetEntitlements returns the Entitlements field if non-nil, zero value otherwise.

### GetEntitlementsOk

`func (o *Ecosystem) GetEntitlementsOk() (*[]string, bool)`

GetEntitlementsOk returns a tuple with the Entitlements field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntitlements

`func (o *Ecosystem) SetEntitlements(v []string)`

SetEntitlements sets Entitlements field to given value.

### HasEntitlements

`func (o *Ecosystem) HasEntitlements() bool`

HasEntitlements returns a boolean if a field has been set.

### GetFeatures

`func (o *Ecosystem) GetFeatures() Features`

GetFeatures returns the Features field if non-nil, zero value otherwise.

### GetFeaturesOk

`func (o *Ecosystem) GetFeaturesOk() (*Features, bool)`

GetFeaturesOk returns a tuple with the Features field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatures

`func (o *Ecosystem) SetFeatures(v Features)`

SetFeatures sets Features field to given value.


### GetId

`func (o *Ecosystem) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Ecosystem) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Ecosystem) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *Ecosystem) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *Ecosystem) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *Ecosystem) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLastPublished

`func (o *Ecosystem) GetLastPublished() time.Time`

GetLastPublished returns the LastPublished field if non-nil, zero value otherwise.

### GetLastPublishedOk

`func (o *Ecosystem) GetLastPublishedOk() (*time.Time, bool)`

GetLastPublishedOk returns a tuple with the LastPublished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastPublished

`func (o *Ecosystem) SetLastPublished(v time.Time)`

SetLastPublished sets LastPublished field to given value.

### HasLastPublished

`func (o *Ecosystem) HasLastPublished() bool`

HasLastPublished returns a boolean if a field has been set.

### GetPackageCount

`func (o *Ecosystem) GetPackageCount() int32`

GetPackageCount returns the PackageCount field if non-nil, zero value otherwise.

### GetPackageCountOk

`func (o *Ecosystem) GetPackageCountOk() (*int32, bool)`

GetPackageCountOk returns a tuple with the PackageCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageCount

`func (o *Ecosystem) SetPackageCount(v int32)`

SetPackageCount sets PackageCount field to given value.

### HasPackageCount

`func (o *Ecosystem) HasPackageCount() bool`

HasPackageCount returns a boolean if a field has been set.

### GetPurlTypes

`func (o *Ecosystem) GetPurlTypes() []string`

GetPurlTypes returns the PurlTypes field if non-nil, zero value otherwise.

### GetPurlTypesOk

`func (o *Ecosystem) GetPurlTypesOk() (*[]string, bool)`

GetPurlTypesOk returns a tuple with the PurlTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurlTypes

`func (o *Ecosystem) SetPurlTypes(v []string)`

SetPurlTypes sets PurlTypes field to given value.


### GetReleases

`func (o *Ecosystem) GetReleases() []Release`

GetReleases returns the Releases field if non-nil, zero value otherwise.

### GetReleasesOk

`func (o *Ecosystem) GetReleasesOk() (*[]Release, bool)`

GetReleasesOk returns a tuple with the Releases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleases

`func (o *Ecosystem) SetReleases(v []Release)`

SetReleases sets Releases field to given value.

### HasReleases

`func (o *Ecosystem) HasReleases() bool`

HasReleases returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


