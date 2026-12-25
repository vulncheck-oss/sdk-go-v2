# AffectedRange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Fixed** | **NullableString** | The version the range ends at, null when it is open. | 
**Introduced** | **string** |  | 
**LastAffected** | Pointer to **string** | The last version known affected when no fix exists. | [optional] 

## Methods

### NewAffectedRange

`func NewAffectedRange(fixed NullableString, introduced string, ) *AffectedRange`

NewAffectedRange instantiates a new AffectedRange object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAffectedRangeWithDefaults

`func NewAffectedRangeWithDefaults() *AffectedRange`

NewAffectedRangeWithDefaults instantiates a new AffectedRange object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFixed

`func (o *AffectedRange) GetFixed() string`

GetFixed returns the Fixed field if non-nil, zero value otherwise.

### GetFixedOk

`func (o *AffectedRange) GetFixedOk() (*string, bool)`

GetFixedOk returns a tuple with the Fixed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixed

`func (o *AffectedRange) SetFixed(v string)`

SetFixed sets Fixed field to given value.


### SetFixedNil

`func (o *AffectedRange) SetFixedNil(b bool)`

 SetFixedNil sets the value for Fixed to be an explicit nil

### UnsetFixed
`func (o *AffectedRange) UnsetFixed()`

UnsetFixed ensures that no value is present for Fixed, not even an explicit nil
### GetIntroduced

`func (o *AffectedRange) GetIntroduced() string`

GetIntroduced returns the Introduced field if non-nil, zero value otherwise.

### GetIntroducedOk

`func (o *AffectedRange) GetIntroducedOk() (*string, bool)`

GetIntroducedOk returns a tuple with the Introduced field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntroduced

`func (o *AffectedRange) SetIntroduced(v string)`

SetIntroduced sets Introduced field to given value.


### GetLastAffected

`func (o *AffectedRange) GetLastAffected() string`

GetLastAffected returns the LastAffected field if non-nil, zero value otherwise.

### GetLastAffectedOk

`func (o *AffectedRange) GetLastAffectedOk() (*string, bool)`

GetLastAffectedOk returns a tuple with the LastAffected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastAffected

`func (o *AffectedRange) SetLastAffected(v string)`

SetLastAffected sets LastAffected field to given value.

### HasLastAffected

`func (o *AffectedRange) HasLastAffected() bool`

HasLastAffected returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


