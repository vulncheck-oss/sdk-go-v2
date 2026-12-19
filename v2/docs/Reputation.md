# Reputation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Abandoned** | Pointer to [**ReputationFlag**](ReputationFlag.md) |  | [optional] 
**Eol** | Pointer to [**ReputationFlag**](ReputationFlag.md) | Set when research marked the package end-of-life. | [optional] 
**Hijackable** | Pointer to [**ReputationFlag**](ReputationFlag.md) | Set when the package&#39;s source repository can be taken over (repojacking), so an update could carry someone else&#39;s code. /v3/purl reports it as &#x60;repo_hijackable&#x60;. | [optional] 
**Malicious** | Pointer to [**ReputationFlag**](ReputationFlag.md) |  | [optional] 
**Typosquat** | Pointer to [**ReputationFlag**](ReputationFlag.md) |  | [optional] 

## Methods

### NewReputation

`func NewReputation() *Reputation`

NewReputation instantiates a new Reputation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReputationWithDefaults

`func NewReputationWithDefaults() *Reputation`

NewReputationWithDefaults instantiates a new Reputation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAbandoned

`func (o *Reputation) GetAbandoned() ReputationFlag`

GetAbandoned returns the Abandoned field if non-nil, zero value otherwise.

### GetAbandonedOk

`func (o *Reputation) GetAbandonedOk() (*ReputationFlag, bool)`

GetAbandonedOk returns a tuple with the Abandoned field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbandoned

`func (o *Reputation) SetAbandoned(v ReputationFlag)`

SetAbandoned sets Abandoned field to given value.

### HasAbandoned

`func (o *Reputation) HasAbandoned() bool`

HasAbandoned returns a boolean if a field has been set.

### GetEol

`func (o *Reputation) GetEol() ReputationFlag`

GetEol returns the Eol field if non-nil, zero value otherwise.

### GetEolOk

`func (o *Reputation) GetEolOk() (*ReputationFlag, bool)`

GetEolOk returns a tuple with the Eol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEol

`func (o *Reputation) SetEol(v ReputationFlag)`

SetEol sets Eol field to given value.

### HasEol

`func (o *Reputation) HasEol() bool`

HasEol returns a boolean if a field has been set.

### GetHijackable

`func (o *Reputation) GetHijackable() ReputationFlag`

GetHijackable returns the Hijackable field if non-nil, zero value otherwise.

### GetHijackableOk

`func (o *Reputation) GetHijackableOk() (*ReputationFlag, bool)`

GetHijackableOk returns a tuple with the Hijackable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHijackable

`func (o *Reputation) SetHijackable(v ReputationFlag)`

SetHijackable sets Hijackable field to given value.

### HasHijackable

`func (o *Reputation) HasHijackable() bool`

HasHijackable returns a boolean if a field has been set.

### GetMalicious

`func (o *Reputation) GetMalicious() ReputationFlag`

GetMalicious returns the Malicious field if non-nil, zero value otherwise.

### GetMaliciousOk

`func (o *Reputation) GetMaliciousOk() (*ReputationFlag, bool)`

GetMaliciousOk returns a tuple with the Malicious field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMalicious

`func (o *Reputation) SetMalicious(v ReputationFlag)`

SetMalicious sets Malicious field to given value.

### HasMalicious

`func (o *Reputation) HasMalicious() bool`

HasMalicious returns a boolean if a field has been set.

### GetTyposquat

`func (o *Reputation) GetTyposquat() ReputationFlag`

GetTyposquat returns the Typosquat field if non-nil, zero value otherwise.

### GetTyposquatOk

`func (o *Reputation) GetTyposquatOk() (*ReputationFlag, bool)`

GetTyposquatOk returns a tuple with the Typosquat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTyposquat

`func (o *Reputation) SetTyposquat(v ReputationFlag)`

SetTyposquat sets Typosquat field to given value.

### HasTyposquat

`func (o *Reputation) HasTyposquat() bool`

HasTyposquat returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


