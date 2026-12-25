# ApiPackage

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

### NewApiPackage

`func NewApiPackage() *ApiPackage`

NewApiPackage instantiates a new ApiPackage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiPackageWithDefaults

`func NewApiPackageWithDefaults() *ApiPackage`

NewApiPackageWithDefaults instantiates a new ApiPackage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEpoch

`func (o *ApiPackage) GetEpoch() string`

GetEpoch returns the Epoch field if non-nil, zero value otherwise.

### GetEpochOk

`func (o *ApiPackage) GetEpochOk() (*string, bool)`

GetEpochOk returns a tuple with the Epoch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEpoch

`func (o *ApiPackage) SetEpoch(v string)`

SetEpoch sets Epoch field to given value.

### HasEpoch

`func (o *ApiPackage) HasEpoch() bool`

HasEpoch returns a boolean if a field has been set.

### GetFilename

`func (o *ApiPackage) GetFilename() string`

GetFilename returns the Filename field if non-nil, zero value otherwise.

### GetFilenameOk

`func (o *ApiPackage) GetFilenameOk() (*string, bool)`

GetFilenameOk returns a tuple with the Filename field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilename

`func (o *ApiPackage) SetFilename(v string)`

SetFilename sets Filename field to given value.

### HasFilename

`func (o *ApiPackage) HasFilename() bool`

HasFilename returns a boolean if a field has been set.

### GetName

`func (o *ApiPackage) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApiPackage) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApiPackage) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ApiPackage) HasName() bool`

HasName returns a boolean if a field has been set.

### GetRelease

`func (o *ApiPackage) GetRelease() string`

GetRelease returns the Release field if non-nil, zero value otherwise.

### GetReleaseOk

`func (o *ApiPackage) GetReleaseOk() (*string, bool)`

GetReleaseOk returns a tuple with the Release field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelease

`func (o *ApiPackage) SetRelease(v string)`

SetRelease sets Release field to given value.

### HasRelease

`func (o *ApiPackage) HasRelease() bool`

HasRelease returns a boolean if a field has been set.

### GetSrc

`func (o *ApiPackage) GetSrc() string`

GetSrc returns the Src field if non-nil, zero value otherwise.

### GetSrcOk

`func (o *ApiPackage) GetSrcOk() (*string, bool)`

GetSrcOk returns a tuple with the Src field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSrc

`func (o *ApiPackage) SetSrc(v string)`

SetSrc sets Src field to given value.

### HasSrc

`func (o *ApiPackage) HasSrc() bool`

HasSrc returns a boolean if a field has been set.

### GetVersion

`func (o *ApiPackage) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ApiPackage) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ApiPackage) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *ApiPackage) HasVersion() bool`

HasVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


