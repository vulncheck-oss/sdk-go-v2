# Coverage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Covered** | **bool** |  | 
**Ecosystem** | **string** |  | 
**Release** | Pointer to **string** |  | [optional] 

## Methods

### NewCoverage

`func NewCoverage(covered bool, ecosystem string, ) *Coverage`

NewCoverage instantiates a new Coverage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCoverageWithDefaults

`func NewCoverageWithDefaults() *Coverage`

NewCoverageWithDefaults instantiates a new Coverage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCovered

`func (o *Coverage) GetCovered() bool`

GetCovered returns the Covered field if non-nil, zero value otherwise.

### GetCoveredOk

`func (o *Coverage) GetCoveredOk() (*bool, bool)`

GetCoveredOk returns a tuple with the Covered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCovered

`func (o *Coverage) SetCovered(v bool)`

SetCovered sets Covered field to given value.


### GetEcosystem

`func (o *Coverage) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *Coverage) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *Coverage) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetRelease

`func (o *Coverage) GetRelease() string`

GetRelease returns the Release field if non-nil, zero value otherwise.

### GetReleaseOk

`func (o *Coverage) GetReleaseOk() (*string, bool)`

GetReleaseOk returns a tuple with the Release field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelease

`func (o *Coverage) SetRelease(v string)`

SetRelease sets Release field to given value.

### HasRelease

`func (o *Coverage) HasRelease() bool`

HasRelease returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


