# AdvisoryPackage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Epoch** | Pointer to **string** | Epoch is the RPM epoch exactly as updateinfo states it, \&quot;0\&quot; included. It is omitted when the source has none, so a record without one encodes exactly as it did before the field existed. | [optional] 
**Filename** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** | sort | [optional] 
**Release** | Pointer to **string** |  | [optional] 
**Src** | Pointer to **string** |  | [optional] 
**Version** | Pointer to **string** |  | [optional] 

## Methods

### NewAdvisoryPackage

`func NewAdvisoryPackage() *AdvisoryPackage`

NewAdvisoryPackage instantiates a new AdvisoryPackage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvisoryPackageWithDefaults

`func NewAdvisoryPackageWithDefaults() *AdvisoryPackage`

NewAdvisoryPackageWithDefaults instantiates a new AdvisoryPackage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEpoch

`func (o *AdvisoryPackage) GetEpoch() string`

GetEpoch returns the Epoch field if non-nil, zero value otherwise.

### GetEpochOk

`func (o *AdvisoryPackage) GetEpochOk() (*string, bool)`

GetEpochOk returns a tuple with the Epoch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEpoch

`func (o *AdvisoryPackage) SetEpoch(v string)`

SetEpoch sets Epoch field to given value.

### HasEpoch

`func (o *AdvisoryPackage) HasEpoch() bool`

HasEpoch returns a boolean if a field has been set.

### GetFilename

`func (o *AdvisoryPackage) GetFilename() string`

GetFilename returns the Filename field if non-nil, zero value otherwise.

### GetFilenameOk

`func (o *AdvisoryPackage) GetFilenameOk() (*string, bool)`

GetFilenameOk returns a tuple with the Filename field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilename

`func (o *AdvisoryPackage) SetFilename(v string)`

SetFilename sets Filename field to given value.

### HasFilename

`func (o *AdvisoryPackage) HasFilename() bool`

HasFilename returns a boolean if a field has been set.

### GetName

`func (o *AdvisoryPackage) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AdvisoryPackage) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AdvisoryPackage) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AdvisoryPackage) HasName() bool`

HasName returns a boolean if a field has been set.

### GetRelease

`func (o *AdvisoryPackage) GetRelease() string`

GetRelease returns the Release field if non-nil, zero value otherwise.

### GetReleaseOk

`func (o *AdvisoryPackage) GetReleaseOk() (*string, bool)`

GetReleaseOk returns a tuple with the Release field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelease

`func (o *AdvisoryPackage) SetRelease(v string)`

SetRelease sets Release field to given value.

### HasRelease

`func (o *AdvisoryPackage) HasRelease() bool`

HasRelease returns a boolean if a field has been set.

### GetSrc

`func (o *AdvisoryPackage) GetSrc() string`

GetSrc returns the Src field if non-nil, zero value otherwise.

### GetSrcOk

`func (o *AdvisoryPackage) GetSrcOk() (*string, bool)`

GetSrcOk returns a tuple with the Src field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSrc

`func (o *AdvisoryPackage) SetSrc(v string)`

SetSrc sets Src field to given value.

### HasSrc

`func (o *AdvisoryPackage) HasSrc() bool`

HasSrc returns a boolean if a field has been set.

### GetVersion

`func (o *AdvisoryPackage) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *AdvisoryPackage) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *AdvisoryPackage) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *AdvisoryPackage) HasVersion() bool`

HasVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


