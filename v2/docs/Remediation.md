# Remediation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Advisory** | Pointer to **NullableString** |  | [optional] 
**Category** | **string** | &#x60;vendor_fix&#x60;: a fixed version ships in the channel &#x60;entitlement&#x60; names. &#x60;none_available&#x60;: no fix yet, &#x60;reason&#x60; says why. &#x60;no_fix_planned&#x60;: the distro has decided not to fix it, &#x60;reason&#x60; says why. | 
**Entitlement** | Pointer to **NullableString** |  | [optional] 
**ParentFix** | Pointer to [**NullableParentFix**](ParentFix.md) |  | [optional] 
**PublishedAt** | Pointer to **NullableString** |  | [optional] 
**Reason** | Pointer to **string** | Why there is no fix, as the distro states it; omitted when it gives none. Under &#x60;none_available&#x60;: &#x60;deferred&#x60;, &#x60;minor_issue&#x60;, &#x60;investigating&#x60;, &#x60;awaiting_rebuild&#x60; (a rebuild distro waiting on its parent&#39;s fix, see &#x60;parent_fix&#x60;). Under &#x60;no_fix_planned&#x60;: &#x60;wont_fix&#x60;, &#x60;end_of_life&#x60;, &#x60;negligible&#x60;. | [optional] 
**Version** | Pointer to **string** | The fixed version, on a &#x60;vendor_fix&#x60; only. | [optional] 

## Methods

### NewRemediation

`func NewRemediation(category string, ) *Remediation`

NewRemediation instantiates a new Remediation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRemediationWithDefaults

`func NewRemediationWithDefaults() *Remediation`

NewRemediationWithDefaults instantiates a new Remediation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdvisory

`func (o *Remediation) GetAdvisory() string`

GetAdvisory returns the Advisory field if non-nil, zero value otherwise.

### GetAdvisoryOk

`func (o *Remediation) GetAdvisoryOk() (*string, bool)`

GetAdvisoryOk returns a tuple with the Advisory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdvisory

`func (o *Remediation) SetAdvisory(v string)`

SetAdvisory sets Advisory field to given value.

### HasAdvisory

`func (o *Remediation) HasAdvisory() bool`

HasAdvisory returns a boolean if a field has been set.

### SetAdvisoryNil

`func (o *Remediation) SetAdvisoryNil(b bool)`

 SetAdvisoryNil sets the value for Advisory to be an explicit nil

### UnsetAdvisory
`func (o *Remediation) UnsetAdvisory()`

UnsetAdvisory ensures that no value is present for Advisory, not even an explicit nil
### GetCategory

`func (o *Remediation) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *Remediation) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *Remediation) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetEntitlement

`func (o *Remediation) GetEntitlement() string`

GetEntitlement returns the Entitlement field if non-nil, zero value otherwise.

### GetEntitlementOk

`func (o *Remediation) GetEntitlementOk() (*string, bool)`

GetEntitlementOk returns a tuple with the Entitlement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntitlement

`func (o *Remediation) SetEntitlement(v string)`

SetEntitlement sets Entitlement field to given value.

### HasEntitlement

`func (o *Remediation) HasEntitlement() bool`

HasEntitlement returns a boolean if a field has been set.

### SetEntitlementNil

`func (o *Remediation) SetEntitlementNil(b bool)`

 SetEntitlementNil sets the value for Entitlement to be an explicit nil

### UnsetEntitlement
`func (o *Remediation) UnsetEntitlement()`

UnsetEntitlement ensures that no value is present for Entitlement, not even an explicit nil
### GetParentFix

`func (o *Remediation) GetParentFix() ParentFix`

GetParentFix returns the ParentFix field if non-nil, zero value otherwise.

### GetParentFixOk

`func (o *Remediation) GetParentFixOk() (*ParentFix, bool)`

GetParentFixOk returns a tuple with the ParentFix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentFix

`func (o *Remediation) SetParentFix(v ParentFix)`

SetParentFix sets ParentFix field to given value.

### HasParentFix

`func (o *Remediation) HasParentFix() bool`

HasParentFix returns a boolean if a field has been set.

### SetParentFixNil

`func (o *Remediation) SetParentFixNil(b bool)`

 SetParentFixNil sets the value for ParentFix to be an explicit nil

### UnsetParentFix
`func (o *Remediation) UnsetParentFix()`

UnsetParentFix ensures that no value is present for ParentFix, not even an explicit nil
### GetPublishedAt

`func (o *Remediation) GetPublishedAt() string`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *Remediation) GetPublishedAtOk() (*string, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *Remediation) SetPublishedAt(v string)`

SetPublishedAt sets PublishedAt field to given value.

### HasPublishedAt

`func (o *Remediation) HasPublishedAt() bool`

HasPublishedAt returns a boolean if a field has been set.

### SetPublishedAtNil

`func (o *Remediation) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *Remediation) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetReason

`func (o *Remediation) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *Remediation) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *Remediation) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *Remediation) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetVersion

`func (o *Remediation) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *Remediation) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *Remediation) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *Remediation) HasVersion() bool`

HasVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


