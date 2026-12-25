# EcosystemDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BinaryCount** | Pointer to **int32** | How many binaries a source row&#39;s package builds; binary&#x3D;true lists them. | [optional] 
**PackageType** | **string** | Whether the purl named a source or a binary package. | 
**Release** | **string** |  | 
**SourcePackage** | Pointer to **string** |  | [optional] 

## Methods

### NewEcosystemDetail

`func NewEcosystemDetail(packageType string, release string, ) *EcosystemDetail`

NewEcosystemDetail instantiates a new EcosystemDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEcosystemDetailWithDefaults

`func NewEcosystemDetailWithDefaults() *EcosystemDetail`

NewEcosystemDetailWithDefaults instantiates a new EcosystemDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBinaryCount

`func (o *EcosystemDetail) GetBinaryCount() int32`

GetBinaryCount returns the BinaryCount field if non-nil, zero value otherwise.

### GetBinaryCountOk

`func (o *EcosystemDetail) GetBinaryCountOk() (*int32, bool)`

GetBinaryCountOk returns a tuple with the BinaryCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinaryCount

`func (o *EcosystemDetail) SetBinaryCount(v int32)`

SetBinaryCount sets BinaryCount field to given value.

### HasBinaryCount

`func (o *EcosystemDetail) HasBinaryCount() bool`

HasBinaryCount returns a boolean if a field has been set.

### GetPackageType

`func (o *EcosystemDetail) GetPackageType() string`

GetPackageType returns the PackageType field if non-nil, zero value otherwise.

### GetPackageTypeOk

`func (o *EcosystemDetail) GetPackageTypeOk() (*string, bool)`

GetPackageTypeOk returns a tuple with the PackageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageType

`func (o *EcosystemDetail) SetPackageType(v string)`

SetPackageType sets PackageType field to given value.


### GetRelease

`func (o *EcosystemDetail) GetRelease() string`

GetRelease returns the Release field if non-nil, zero value otherwise.

### GetReleaseOk

`func (o *EcosystemDetail) GetReleaseOk() (*string, bool)`

GetReleaseOk returns a tuple with the Release field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelease

`func (o *EcosystemDetail) SetRelease(v string)`

SetRelease sets Release field to given value.


### GetSourcePackage

`func (o *EcosystemDetail) GetSourcePackage() string`

GetSourcePackage returns the SourcePackage field if non-nil, zero value otherwise.

### GetSourcePackageOk

`func (o *EcosystemDetail) GetSourcePackageOk() (*string, bool)`

GetSourcePackageOk returns a tuple with the SourcePackage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePackage

`func (o *EcosystemDetail) SetSourcePackage(v string)`

SetSourcePackage sets SourcePackage field to given value.

### HasSourcePackage

`func (o *EcosystemDetail) HasSourcePackage() bool`

HasSourcePackage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


