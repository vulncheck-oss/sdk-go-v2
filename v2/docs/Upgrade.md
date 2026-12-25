# Upgrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Entitlement** | **NullableString** | The paid channel the version ships in; null for the free archive. | 
**Remaining** | **int32** |  | 
**Resolves** | **int32** |  | 
**Version** | **string** |  | 

## Methods

### NewUpgrade

`func NewUpgrade(entitlement NullableString, remaining int32, resolves int32, version string, ) *Upgrade`

NewUpgrade instantiates a new Upgrade object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpgradeWithDefaults

`func NewUpgradeWithDefaults() *Upgrade`

NewUpgradeWithDefaults instantiates a new Upgrade object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEntitlement

`func (o *Upgrade) GetEntitlement() string`

GetEntitlement returns the Entitlement field if non-nil, zero value otherwise.

### GetEntitlementOk

`func (o *Upgrade) GetEntitlementOk() (*string, bool)`

GetEntitlementOk returns a tuple with the Entitlement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntitlement

`func (o *Upgrade) SetEntitlement(v string)`

SetEntitlement sets Entitlement field to given value.


### SetEntitlementNil

`func (o *Upgrade) SetEntitlementNil(b bool)`

 SetEntitlementNil sets the value for Entitlement to be an explicit nil

### UnsetEntitlement
`func (o *Upgrade) UnsetEntitlement()`

UnsetEntitlement ensures that no value is present for Entitlement, not even an explicit nil
### GetRemaining

`func (o *Upgrade) GetRemaining() int32`

GetRemaining returns the Remaining field if non-nil, zero value otherwise.

### GetRemainingOk

`func (o *Upgrade) GetRemainingOk() (*int32, bool)`

GetRemainingOk returns a tuple with the Remaining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemaining

`func (o *Upgrade) SetRemaining(v int32)`

SetRemaining sets Remaining field to given value.


### GetResolves

`func (o *Upgrade) GetResolves() int32`

GetResolves returns the Resolves field if non-nil, zero value otherwise.

### GetResolvesOk

`func (o *Upgrade) GetResolvesOk() (*int32, bool)`

GetResolvesOk returns a tuple with the Resolves field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolves

`func (o *Upgrade) SetResolves(v int32)`

SetResolves sets Resolves field to given value.


### GetVersion

`func (o *Upgrade) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *Upgrade) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *Upgrade) SetVersion(v string)`

SetVersion sets Version field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


