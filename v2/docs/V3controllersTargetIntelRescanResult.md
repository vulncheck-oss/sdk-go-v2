# V3controllersTargetIntelRescanResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Result** | Pointer to **string** | Result is queued (scanned under this request), deduplicated (the org requested this target within the dedup window, so the earlier request covers it) or ineligible (the whole target is on the IP exclusion list). | [optional] 
**ScanId** | Pointer to **string** | ScanID is the request whose rescan covers the target: this request&#39;s id when Result is queued, the earlier request&#39;s when deduplicated. Unset when ineligible. | [optional] 
**Target** | Pointer to [**V3controllersTargetIntelRescanTarget**](V3controllersTargetIntelRescanTarget.md) |  | [optional] 

## Methods

### NewV3controllersTargetIntelRescanResult

`func NewV3controllersTargetIntelRescanResult() *V3controllersTargetIntelRescanResult`

NewV3controllersTargetIntelRescanResult instantiates a new V3controllersTargetIntelRescanResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV3controllersTargetIntelRescanResultWithDefaults

`func NewV3controllersTargetIntelRescanResultWithDefaults() *V3controllersTargetIntelRescanResult`

NewV3controllersTargetIntelRescanResultWithDefaults instantiates a new V3controllersTargetIntelRescanResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResult

`func (o *V3controllersTargetIntelRescanResult) GetResult() string`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *V3controllersTargetIntelRescanResult) GetResultOk() (*string, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *V3controllersTargetIntelRescanResult) SetResult(v string)`

SetResult sets Result field to given value.

### HasResult

`func (o *V3controllersTargetIntelRescanResult) HasResult() bool`

HasResult returns a boolean if a field has been set.

### GetScanId

`func (o *V3controllersTargetIntelRescanResult) GetScanId() string`

GetScanId returns the ScanId field if non-nil, zero value otherwise.

### GetScanIdOk

`func (o *V3controllersTargetIntelRescanResult) GetScanIdOk() (*string, bool)`

GetScanIdOk returns a tuple with the ScanId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScanId

`func (o *V3controllersTargetIntelRescanResult) SetScanId(v string)`

SetScanId sets ScanId field to given value.

### HasScanId

`func (o *V3controllersTargetIntelRescanResult) HasScanId() bool`

HasScanId returns a boolean if a field has been set.

### GetTarget

`func (o *V3controllersTargetIntelRescanResult) GetTarget() V3controllersTargetIntelRescanTarget`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *V3controllersTargetIntelRescanResult) GetTargetOk() (*V3controllersTargetIntelRescanTarget, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *V3controllersTargetIntelRescanResult) SetTarget(v V3controllersTargetIntelRescanTarget)`

SetTarget sets Target field to given value.

### HasTarget

`func (o *V3controllersTargetIntelRescanResult) HasTarget() bool`

HasTarget returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


