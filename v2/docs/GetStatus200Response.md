# GetStatus200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **float32** | Server-side processing time in seconds. | 
**Meta** | [**Meta**](Meta.md) |  | 
**Data** | Pointer to [**Status**](Status.md) |  | [optional] 

## Methods

### NewGetStatus200Response

`func NewGetStatus200Response(benchmark float32, meta Meta, ) *GetStatus200Response`

NewGetStatus200Response instantiates a new GetStatus200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetStatus200ResponseWithDefaults

`func NewGetStatus200ResponseWithDefaults() *GetStatus200Response`

NewGetStatus200ResponseWithDefaults instantiates a new GetStatus200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *GetStatus200Response) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *GetStatus200Response) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *GetStatus200Response) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.


### GetMeta

`func (o *GetStatus200Response) GetMeta() Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetStatus200Response) GetMetaOk() (*Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetStatus200Response) SetMeta(v Meta)`

SetMeta sets Meta field to given value.


### GetData

`func (o *GetStatus200Response) GetData() Status`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetStatus200Response) GetDataOk() (*Status, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetStatus200Response) SetData(v Status)`

SetData sets Data field to given value.

### HasData

`func (o *GetStatus200Response) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


