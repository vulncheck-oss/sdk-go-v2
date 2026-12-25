# GetEcosystem200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **float32** | Server-side processing time in seconds. | 
**Meta** | [**Meta**](Meta.md) |  | 
**Data** | Pointer to [**Ecosystem**](Ecosystem.md) |  | [optional] 

## Methods

### NewGetEcosystem200Response

`func NewGetEcosystem200Response(benchmark float32, meta Meta, ) *GetEcosystem200Response`

NewGetEcosystem200Response instantiates a new GetEcosystem200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetEcosystem200ResponseWithDefaults

`func NewGetEcosystem200ResponseWithDefaults() *GetEcosystem200Response`

NewGetEcosystem200ResponseWithDefaults instantiates a new GetEcosystem200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *GetEcosystem200Response) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *GetEcosystem200Response) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *GetEcosystem200Response) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.


### GetMeta

`func (o *GetEcosystem200Response) GetMeta() Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetEcosystem200Response) GetMetaOk() (*Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetEcosystem200Response) SetMeta(v Meta)`

SetMeta sets Meta field to given value.


### GetData

`func (o *GetEcosystem200Response) GetData() Ecosystem`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetEcosystem200Response) GetDataOk() (*Ecosystem, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetEcosystem200Response) SetData(v Ecosystem)`

SetData sets Data field to given value.

### HasData

`func (o *GetEcosystem200Response) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


