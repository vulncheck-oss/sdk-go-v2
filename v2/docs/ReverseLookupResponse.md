# ReverseLookupResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **float32** | Server-side processing time in seconds. | 
**Meta** | [**ReverseMeta**](ReverseMeta.md) |  | 
**Data** | Pointer to [**[]ReverseEntry**](ReverseEntry.md) |  | [optional] 

## Methods

### NewReverseLookupResponse

`func NewReverseLookupResponse(benchmark float32, meta ReverseMeta, ) *ReverseLookupResponse`

NewReverseLookupResponse instantiates a new ReverseLookupResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReverseLookupResponseWithDefaults

`func NewReverseLookupResponseWithDefaults() *ReverseLookupResponse`

NewReverseLookupResponseWithDefaults instantiates a new ReverseLookupResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *ReverseLookupResponse) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *ReverseLookupResponse) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *ReverseLookupResponse) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.


### GetMeta

`func (o *ReverseLookupResponse) GetMeta() ReverseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ReverseLookupResponse) GetMetaOk() (*ReverseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ReverseLookupResponse) SetMeta(v ReverseMeta)`

SetMeta sets Meta field to given value.


### GetData

`func (o *ReverseLookupResponse) GetData() []ReverseEntry`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ReverseLookupResponse) GetDataOk() (*[]ReverseEntry, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ReverseLookupResponse) SetData(v []ReverseEntry)`

SetData sets Data field to given value.

### HasData

`func (o *ReverseLookupResponse) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


