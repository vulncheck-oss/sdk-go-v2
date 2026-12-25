# FileBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Benchmark** | **float32** | Server-side processing time in seconds. | 
**Meta** | [**FileBatchMeta**](FileBatchMeta.md) |  | 
**Data** | Pointer to [**[]FileRecord**](FileRecord.md) |  | [optional] 

## Methods

### NewFileBatchResponse

`func NewFileBatchResponse(benchmark float32, meta FileBatchMeta, ) *FileBatchResponse`

NewFileBatchResponse instantiates a new FileBatchResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileBatchResponseWithDefaults

`func NewFileBatchResponseWithDefaults() *FileBatchResponse`

NewFileBatchResponseWithDefaults instantiates a new FileBatchResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBenchmark

`func (o *FileBatchResponse) GetBenchmark() float32`

GetBenchmark returns the Benchmark field if non-nil, zero value otherwise.

### GetBenchmarkOk

`func (o *FileBatchResponse) GetBenchmarkOk() (*float32, bool)`

GetBenchmarkOk returns a tuple with the Benchmark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBenchmark

`func (o *FileBatchResponse) SetBenchmark(v float32)`

SetBenchmark sets Benchmark field to given value.


### GetMeta

`func (o *FileBatchResponse) GetMeta() FileBatchMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *FileBatchResponse) GetMetaOk() (*FileBatchMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *FileBatchResponse) SetMeta(v FileBatchMeta)`

SetMeta sets Meta field to given value.


### GetData

`func (o *FileBatchResponse) GetData() []FileRecord`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *FileBatchResponse) GetDataOk() (*[]FileRecord, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *FileBatchResponse) SetData(v []FileRecord)`

SetData sets Data field to given value.

### HasData

`func (o *FileBatchResponse) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


