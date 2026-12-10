# V3controllersTargetIntelRescanTargetStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | Pointer to **string** | Status is completed once the target-intel index holds records from this rescan within the target, queued until then, and no_response once the wait window has passed without any. It is stale once your organization has requested the same target again; look that request up instead. | [optional] 
**SupersededBy** | Pointer to **string** | SupersededBy is the newer request for this target when Status is stale. | [optional] 
**Target** | Pointer to [**V3controllersTargetIntelRescanTarget**](V3controllersTargetIntelRescanTarget.md) |  | [optional] 

## Methods

### NewV3controllersTargetIntelRescanTargetStatus

`func NewV3controllersTargetIntelRescanTargetStatus() *V3controllersTargetIntelRescanTargetStatus`

NewV3controllersTargetIntelRescanTargetStatus instantiates a new V3controllersTargetIntelRescanTargetStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV3controllersTargetIntelRescanTargetStatusWithDefaults

`func NewV3controllersTargetIntelRescanTargetStatusWithDefaults() *V3controllersTargetIntelRescanTargetStatus`

NewV3controllersTargetIntelRescanTargetStatusWithDefaults instantiates a new V3controllersTargetIntelRescanTargetStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *V3controllersTargetIntelRescanTargetStatus) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *V3controllersTargetIntelRescanTargetStatus) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *V3controllersTargetIntelRescanTargetStatus) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *V3controllersTargetIntelRescanTargetStatus) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSupersededBy

`func (o *V3controllersTargetIntelRescanTargetStatus) GetSupersededBy() string`

GetSupersededBy returns the SupersededBy field if non-nil, zero value otherwise.

### GetSupersededByOk

`func (o *V3controllersTargetIntelRescanTargetStatus) GetSupersededByOk() (*string, bool)`

GetSupersededByOk returns a tuple with the SupersededBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupersededBy

`func (o *V3controllersTargetIntelRescanTargetStatus) SetSupersededBy(v string)`

SetSupersededBy sets SupersededBy field to given value.

### HasSupersededBy

`func (o *V3controllersTargetIntelRescanTargetStatus) HasSupersededBy() bool`

HasSupersededBy returns a boolean if a field has been set.

### GetTarget

`func (o *V3controllersTargetIntelRescanTargetStatus) GetTarget() V3controllersTargetIntelRescanTarget`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *V3controllersTargetIntelRescanTargetStatus) GetTargetOk() (*V3controllersTargetIntelRescanTarget, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *V3controllersTargetIntelRescanTargetStatus) SetTarget(v V3controllersTargetIntelRescanTarget)`

SetTarget sets Target field to given value.

### HasTarget

`func (o *V3controllersTargetIntelRescanTargetStatus) HasTarget() bool`

HasTarget returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


