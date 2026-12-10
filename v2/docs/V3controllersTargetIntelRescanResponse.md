# V3controllersTargetIntelRescanResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | ID and RequestedAt describe this request. They are set when at least one target is queued; every row its rescan produces carries scan_id &#x3D; ID. | [optional] 
**RequestedAt** | Pointer to **string** |  | [optional] 
**Targets** | Pointer to [**[]V3controllersTargetIntelRescanResult**](V3controllersTargetIntelRescanResult.md) |  | [optional] 

## Methods

### NewV3controllersTargetIntelRescanResponse

`func NewV3controllersTargetIntelRescanResponse() *V3controllersTargetIntelRescanResponse`

NewV3controllersTargetIntelRescanResponse instantiates a new V3controllersTargetIntelRescanResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV3controllersTargetIntelRescanResponseWithDefaults

`func NewV3controllersTargetIntelRescanResponseWithDefaults() *V3controllersTargetIntelRescanResponse`

NewV3controllersTargetIntelRescanResponseWithDefaults instantiates a new V3controllersTargetIntelRescanResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *V3controllersTargetIntelRescanResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *V3controllersTargetIntelRescanResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *V3controllersTargetIntelRescanResponse) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *V3controllersTargetIntelRescanResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetRequestedAt

`func (o *V3controllersTargetIntelRescanResponse) GetRequestedAt() string`

GetRequestedAt returns the RequestedAt field if non-nil, zero value otherwise.

### GetRequestedAtOk

`func (o *V3controllersTargetIntelRescanResponse) GetRequestedAtOk() (*string, bool)`

GetRequestedAtOk returns a tuple with the RequestedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedAt

`func (o *V3controllersTargetIntelRescanResponse) SetRequestedAt(v string)`

SetRequestedAt sets RequestedAt field to given value.

### HasRequestedAt

`func (o *V3controllersTargetIntelRescanResponse) HasRequestedAt() bool`

HasRequestedAt returns a boolean if a field has been set.

### GetTargets

`func (o *V3controllersTargetIntelRescanResponse) GetTargets() []V3controllersTargetIntelRescanResult`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *V3controllersTargetIntelRescanResponse) GetTargetsOk() (*[]V3controllersTargetIntelRescanResult, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *V3controllersTargetIntelRescanResponse) SetTargets(v []V3controllersTargetIntelRescanResult)`

SetTargets sets Targets field to given value.

### HasTargets

`func (o *V3controllersTargetIntelRescanResponse) HasTargets() bool`

HasTargets returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


