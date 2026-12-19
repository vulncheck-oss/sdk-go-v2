# ParentFix

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Advisory** | Pointer to **string** |  | [optional] 
**Distro** | **string** |  | 
**Version** | **string** |  | 

## Methods

### NewParentFix

`func NewParentFix(distro string, version string, ) *ParentFix`

NewParentFix instantiates a new ParentFix object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewParentFixWithDefaults

`func NewParentFixWithDefaults() *ParentFix`

NewParentFixWithDefaults instantiates a new ParentFix object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdvisory

`func (o *ParentFix) GetAdvisory() string`

GetAdvisory returns the Advisory field if non-nil, zero value otherwise.

### GetAdvisoryOk

`func (o *ParentFix) GetAdvisoryOk() (*string, bool)`

GetAdvisoryOk returns a tuple with the Advisory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdvisory

`func (o *ParentFix) SetAdvisory(v string)`

SetAdvisory sets Advisory field to given value.

### HasAdvisory

`func (o *ParentFix) HasAdvisory() bool`

HasAdvisory returns a boolean if a field has been set.

### GetDistro

`func (o *ParentFix) GetDistro() string`

GetDistro returns the Distro field if non-nil, zero value otherwise.

### GetDistroOk

`func (o *ParentFix) GetDistroOk() (*string, bool)`

GetDistroOk returns a tuple with the Distro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistro

`func (o *ParentFix) SetDistro(v string)`

SetDistro sets Distro field to given value.


### GetVersion

`func (o *ParentFix) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ParentFix) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ParentFix) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


