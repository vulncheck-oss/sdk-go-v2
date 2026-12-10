# V3controllersTargetIntelRescanStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** |  | [optional] 
**RequestedAt** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** | Status is queued while any target is still waiting for records, else completed if any target produced records, else stale if any target has since been requested again, else no_response: the wait window passed with nothing answering. A completed request&#39;s records are paged from GET /index/target-intel?scan_id&#x3D;&lt;id&gt;. | [optional] 
**Targets** | Pointer to [**[]V3controllersTargetIntelRescanTargetStatus**](V3controllersTargetIntelRescanTargetStatus.md) |  | [optional] 

## Methods

### NewV3controllersTargetIntelRescanStatusResponse

`func NewV3controllersTargetIntelRescanStatusResponse() *V3controllersTargetIntelRescanStatusResponse`

NewV3controllersTargetIntelRescanStatusResponse instantiates a new V3controllersTargetIntelRescanStatusResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV3controllersTargetIntelRescanStatusResponseWithDefaults

`func NewV3controllersTargetIntelRescanStatusResponseWithDefaults() *V3controllersTargetIntelRescanStatusResponse`

NewV3controllersTargetIntelRescanStatusResponseWithDefaults instantiates a new V3controllersTargetIntelRescanStatusResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *V3controllersTargetIntelRescanStatusResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *V3controllersTargetIntelRescanStatusResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *V3controllersTargetIntelRescanStatusResponse) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *V3controllersTargetIntelRescanStatusResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetRequestedAt

`func (o *V3controllersTargetIntelRescanStatusResponse) GetRequestedAt() string`

GetRequestedAt returns the RequestedAt field if non-nil, zero value otherwise.

### GetRequestedAtOk

`func (o *V3controllersTargetIntelRescanStatusResponse) GetRequestedAtOk() (*string, bool)`

GetRequestedAtOk returns a tuple with the RequestedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedAt

`func (o *V3controllersTargetIntelRescanStatusResponse) SetRequestedAt(v string)`

SetRequestedAt sets RequestedAt field to given value.

### HasRequestedAt

`func (o *V3controllersTargetIntelRescanStatusResponse) HasRequestedAt() bool`

HasRequestedAt returns a boolean if a field has been set.

### GetStatus

`func (o *V3controllersTargetIntelRescanStatusResponse) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *V3controllersTargetIntelRescanStatusResponse) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *V3controllersTargetIntelRescanStatusResponse) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *V3controllersTargetIntelRescanStatusResponse) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetTargets

`func (o *V3controllersTargetIntelRescanStatusResponse) GetTargets() []V3controllersTargetIntelRescanTargetStatus`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *V3controllersTargetIntelRescanStatusResponse) GetTargetsOk() (*[]V3controllersTargetIntelRescanTargetStatus, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *V3controllersTargetIntelRescanStatusResponse) SetTargets(v []V3controllersTargetIntelRescanTargetStatus)`

SetTargets sets Targets field to given value.

### HasTargets

`func (o *V3controllersTargetIntelRescanStatusResponse) HasTargets() bool`

HasTargets returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


