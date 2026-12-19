# ReverseCoverage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Covered** | **bool** |  | 
**Ecosystem** | **string** |  | 
**SourcePackages** | **NullableInt32** |  | 

## Methods

### NewReverseCoverage

`func NewReverseCoverage(covered bool, ecosystem string, sourcePackages NullableInt32, ) *ReverseCoverage`

NewReverseCoverage instantiates a new ReverseCoverage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReverseCoverageWithDefaults

`func NewReverseCoverageWithDefaults() *ReverseCoverage`

NewReverseCoverageWithDefaults instantiates a new ReverseCoverage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCovered

`func (o *ReverseCoverage) GetCovered() bool`

GetCovered returns the Covered field if non-nil, zero value otherwise.

### GetCoveredOk

`func (o *ReverseCoverage) GetCoveredOk() (*bool, bool)`

GetCoveredOk returns a tuple with the Covered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCovered

`func (o *ReverseCoverage) SetCovered(v bool)`

SetCovered sets Covered field to given value.


### GetEcosystem

`func (o *ReverseCoverage) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *ReverseCoverage) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *ReverseCoverage) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetSourcePackages

`func (o *ReverseCoverage) GetSourcePackages() int32`

GetSourcePackages returns the SourcePackages field if non-nil, zero value otherwise.

### GetSourcePackagesOk

`func (o *ReverseCoverage) GetSourcePackagesOk() (*int32, bool)`

GetSourcePackagesOk returns a tuple with the SourcePackages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePackages

`func (o *ReverseCoverage) SetSourcePackages(v int32)`

SetSourcePackages sets SourcePackages field to given value.


### SetSourcePackagesNil

`func (o *ReverseCoverage) SetSourcePackagesNil(b bool)`

 SetSourcePackagesNil sets the value for SourcePackages to be an explicit nil

### UnsetSourcePackages
`func (o *ReverseCoverage) UnsetSourcePackages()`

UnsetSourcePackages ensures that no value is present for SourcePackages, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


