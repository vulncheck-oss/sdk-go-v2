# AdvisoryWordfenceSoftware

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AffectedVersions** | Pointer to [**[]AdvisoryWordfenceVersionRange**](AdvisoryWordfenceVersionRange.md) |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Patched** | Pointer to **bool** |  | [optional] 
**PatchedVersions** | Pointer to **[]string** |  | [optional] 
**Remediation** | Pointer to **string** |  | [optional] 
**Slug** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** | plugin | theme | core | [optional] 

## Methods

### NewAdvisoryWordfenceSoftware

`func NewAdvisoryWordfenceSoftware() *AdvisoryWordfenceSoftware`

NewAdvisoryWordfenceSoftware instantiates a new AdvisoryWordfenceSoftware object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdvisoryWordfenceSoftwareWithDefaults

`func NewAdvisoryWordfenceSoftwareWithDefaults() *AdvisoryWordfenceSoftware`

NewAdvisoryWordfenceSoftwareWithDefaults instantiates a new AdvisoryWordfenceSoftware object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAffectedVersions

`func (o *AdvisoryWordfenceSoftware) GetAffectedVersions() []AdvisoryWordfenceVersionRange`

GetAffectedVersions returns the AffectedVersions field if non-nil, zero value otherwise.

### GetAffectedVersionsOk

`func (o *AdvisoryWordfenceSoftware) GetAffectedVersionsOk() (*[]AdvisoryWordfenceVersionRange, bool)`

GetAffectedVersionsOk returns a tuple with the AffectedVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAffectedVersions

`func (o *AdvisoryWordfenceSoftware) SetAffectedVersions(v []AdvisoryWordfenceVersionRange)`

SetAffectedVersions sets AffectedVersions field to given value.

### HasAffectedVersions

`func (o *AdvisoryWordfenceSoftware) HasAffectedVersions() bool`

HasAffectedVersions returns a boolean if a field has been set.

### GetName

`func (o *AdvisoryWordfenceSoftware) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AdvisoryWordfenceSoftware) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AdvisoryWordfenceSoftware) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AdvisoryWordfenceSoftware) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPatched

`func (o *AdvisoryWordfenceSoftware) GetPatched() bool`

GetPatched returns the Patched field if non-nil, zero value otherwise.

### GetPatchedOk

`func (o *AdvisoryWordfenceSoftware) GetPatchedOk() (*bool, bool)`

GetPatchedOk returns a tuple with the Patched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatched

`func (o *AdvisoryWordfenceSoftware) SetPatched(v bool)`

SetPatched sets Patched field to given value.

### HasPatched

`func (o *AdvisoryWordfenceSoftware) HasPatched() bool`

HasPatched returns a boolean if a field has been set.

### GetPatchedVersions

`func (o *AdvisoryWordfenceSoftware) GetPatchedVersions() []string`

GetPatchedVersions returns the PatchedVersions field if non-nil, zero value otherwise.

### GetPatchedVersionsOk

`func (o *AdvisoryWordfenceSoftware) GetPatchedVersionsOk() (*[]string, bool)`

GetPatchedVersionsOk returns a tuple with the PatchedVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatchedVersions

`func (o *AdvisoryWordfenceSoftware) SetPatchedVersions(v []string)`

SetPatchedVersions sets PatchedVersions field to given value.

### HasPatchedVersions

`func (o *AdvisoryWordfenceSoftware) HasPatchedVersions() bool`

HasPatchedVersions returns a boolean if a field has been set.

### GetRemediation

`func (o *AdvisoryWordfenceSoftware) GetRemediation() string`

GetRemediation returns the Remediation field if non-nil, zero value otherwise.

### GetRemediationOk

`func (o *AdvisoryWordfenceSoftware) GetRemediationOk() (*string, bool)`

GetRemediationOk returns a tuple with the Remediation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemediation

`func (o *AdvisoryWordfenceSoftware) SetRemediation(v string)`

SetRemediation sets Remediation field to given value.

### HasRemediation

`func (o *AdvisoryWordfenceSoftware) HasRemediation() bool`

HasRemediation returns a boolean if a field has been set.

### GetSlug

`func (o *AdvisoryWordfenceSoftware) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *AdvisoryWordfenceSoftware) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *AdvisoryWordfenceSoftware) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *AdvisoryWordfenceSoftware) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetType

`func (o *AdvisoryWordfenceSoftware) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AdvisoryWordfenceSoftware) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AdvisoryWordfenceSoftware) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AdvisoryWordfenceSoftware) HasType() bool`

HasType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


