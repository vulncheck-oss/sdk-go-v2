# ReverseEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AffectedRange** | [**NullableAffectedRange**](AffectedRange.md) |  | 
**Binaries** | Pointer to **[]string** | The binaries a source package&#39;s range is limited to; absent when it states the range for all of them, and on a binary row. | [optional] 
**Ecosystem** | **string** |  | 
**EcosystemDetail** | Pointer to [**EcosystemDetail**](EcosystemDetail.md) | The distro-specific fields; absent on a language row. | [optional] 
**FixedVersion** | **NullableString** |  | 
**InheritedFrom** | **NullableString** |  | 
**Kind** | **string** |  | 
**Name** | **string** |  | 
**Namespace** | **string** |  | 
**Purl** | **string** |  | 
**Remediations** | [**[]Remediation**](Remediation.md) |  | 
**Source** | **string** |  | 
**Status** | [**VulnerabilityStatus**](VulnerabilityStatus.md) |  | 

## Methods

### NewReverseEntry

`func NewReverseEntry(affectedRange NullableAffectedRange, ecosystem string, fixedVersion NullableString, inheritedFrom NullableString, kind string, name string, namespace string, purl string, remediations []Remediation, source string, status VulnerabilityStatus, ) *ReverseEntry`

NewReverseEntry instantiates a new ReverseEntry object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReverseEntryWithDefaults

`func NewReverseEntryWithDefaults() *ReverseEntry`

NewReverseEntryWithDefaults instantiates a new ReverseEntry object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAffectedRange

`func (o *ReverseEntry) GetAffectedRange() AffectedRange`

GetAffectedRange returns the AffectedRange field if non-nil, zero value otherwise.

### GetAffectedRangeOk

`func (o *ReverseEntry) GetAffectedRangeOk() (*AffectedRange, bool)`

GetAffectedRangeOk returns a tuple with the AffectedRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAffectedRange

`func (o *ReverseEntry) SetAffectedRange(v AffectedRange)`

SetAffectedRange sets AffectedRange field to given value.


### SetAffectedRangeNil

`func (o *ReverseEntry) SetAffectedRangeNil(b bool)`

 SetAffectedRangeNil sets the value for AffectedRange to be an explicit nil

### UnsetAffectedRange
`func (o *ReverseEntry) UnsetAffectedRange()`

UnsetAffectedRange ensures that no value is present for AffectedRange, not even an explicit nil
### GetBinaries

`func (o *ReverseEntry) GetBinaries() []string`

GetBinaries returns the Binaries field if non-nil, zero value otherwise.

### GetBinariesOk

`func (o *ReverseEntry) GetBinariesOk() (*[]string, bool)`

GetBinariesOk returns a tuple with the Binaries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinaries

`func (o *ReverseEntry) SetBinaries(v []string)`

SetBinaries sets Binaries field to given value.

### HasBinaries

`func (o *ReverseEntry) HasBinaries() bool`

HasBinaries returns a boolean if a field has been set.

### GetEcosystem

`func (o *ReverseEntry) GetEcosystem() string`

GetEcosystem returns the Ecosystem field if non-nil, zero value otherwise.

### GetEcosystemOk

`func (o *ReverseEntry) GetEcosystemOk() (*string, bool)`

GetEcosystemOk returns a tuple with the Ecosystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystem

`func (o *ReverseEntry) SetEcosystem(v string)`

SetEcosystem sets Ecosystem field to given value.


### GetEcosystemDetail

`func (o *ReverseEntry) GetEcosystemDetail() EcosystemDetail`

GetEcosystemDetail returns the EcosystemDetail field if non-nil, zero value otherwise.

### GetEcosystemDetailOk

`func (o *ReverseEntry) GetEcosystemDetailOk() (*EcosystemDetail, bool)`

GetEcosystemDetailOk returns a tuple with the EcosystemDetail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEcosystemDetail

`func (o *ReverseEntry) SetEcosystemDetail(v EcosystemDetail)`

SetEcosystemDetail sets EcosystemDetail field to given value.

### HasEcosystemDetail

`func (o *ReverseEntry) HasEcosystemDetail() bool`

HasEcosystemDetail returns a boolean if a field has been set.

### GetFixedVersion

`func (o *ReverseEntry) GetFixedVersion() string`

GetFixedVersion returns the FixedVersion field if non-nil, zero value otherwise.

### GetFixedVersionOk

`func (o *ReverseEntry) GetFixedVersionOk() (*string, bool)`

GetFixedVersionOk returns a tuple with the FixedVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedVersion

`func (o *ReverseEntry) SetFixedVersion(v string)`

SetFixedVersion sets FixedVersion field to given value.


### SetFixedVersionNil

`func (o *ReverseEntry) SetFixedVersionNil(b bool)`

 SetFixedVersionNil sets the value for FixedVersion to be an explicit nil

### UnsetFixedVersion
`func (o *ReverseEntry) UnsetFixedVersion()`

UnsetFixedVersion ensures that no value is present for FixedVersion, not even an explicit nil
### GetInheritedFrom

`func (o *ReverseEntry) GetInheritedFrom() string`

GetInheritedFrom returns the InheritedFrom field if non-nil, zero value otherwise.

### GetInheritedFromOk

`func (o *ReverseEntry) GetInheritedFromOk() (*string, bool)`

GetInheritedFromOk returns a tuple with the InheritedFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInheritedFrom

`func (o *ReverseEntry) SetInheritedFrom(v string)`

SetInheritedFrom sets InheritedFrom field to given value.


### SetInheritedFromNil

`func (o *ReverseEntry) SetInheritedFromNil(b bool)`

 SetInheritedFromNil sets the value for InheritedFrom to be an explicit nil

### UnsetInheritedFrom
`func (o *ReverseEntry) UnsetInheritedFrom()`

UnsetInheritedFrom ensures that no value is present for InheritedFrom, not even an explicit nil
### GetKind

`func (o *ReverseEntry) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ReverseEntry) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ReverseEntry) SetKind(v string)`

SetKind sets Kind field to given value.


### GetName

`func (o *ReverseEntry) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ReverseEntry) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ReverseEntry) SetName(v string)`

SetName sets Name field to given value.


### GetNamespace

`func (o *ReverseEntry) GetNamespace() string`

GetNamespace returns the Namespace field if non-nil, zero value otherwise.

### GetNamespaceOk

`func (o *ReverseEntry) GetNamespaceOk() (*string, bool)`

GetNamespaceOk returns a tuple with the Namespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNamespace

`func (o *ReverseEntry) SetNamespace(v string)`

SetNamespace sets Namespace field to given value.


### GetPurl

`func (o *ReverseEntry) GetPurl() string`

GetPurl returns the Purl field if non-nil, zero value otherwise.

### GetPurlOk

`func (o *ReverseEntry) GetPurlOk() (*string, bool)`

GetPurlOk returns a tuple with the Purl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurl

`func (o *ReverseEntry) SetPurl(v string)`

SetPurl sets Purl field to given value.


### GetRemediations

`func (o *ReverseEntry) GetRemediations() []Remediation`

GetRemediations returns the Remediations field if non-nil, zero value otherwise.

### GetRemediationsOk

`func (o *ReverseEntry) GetRemediationsOk() (*[]Remediation, bool)`

GetRemediationsOk returns a tuple with the Remediations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemediations

`func (o *ReverseEntry) SetRemediations(v []Remediation)`

SetRemediations sets Remediations field to given value.


### GetSource

`func (o *ReverseEntry) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ReverseEntry) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ReverseEntry) SetSource(v string)`

SetSource sets Source field to given value.


### GetStatus

`func (o *ReverseEntry) GetStatus() VulnerabilityStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ReverseEntry) GetStatusOk() (*VulnerabilityStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ReverseEntry) SetStatus(v VulnerabilityStatus)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


